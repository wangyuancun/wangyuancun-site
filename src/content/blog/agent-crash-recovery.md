---
title: "快照救不了外部副作用：Agent 崩溃恢复为什么需要“意图—完成”两段记录"
date: 2026-12-14T20:51:00+08:00
summary: "一个带副作用的工具调用，只做状态快照救不回来。顺着 agentscope-java 的 journal 层，看意图与完成两段记录怎么补齐崩溃窗口，以及幂等键的真实边界。"
tags: ["Agent", "AgentScope", "崩溃恢复", "源码"]
wechatUrl: "https://mp.weixin.qq.com/s/9FvvqCT1RgFphGP2p8CVLQ"
cover: /images/blog/agent-crash-recovery/cover.png
titleEn: "Why a Snapshot Cannot Save External Side Effects"
summaryEn: "A tool call with side effects cannot be recovered from a state snapshot alone. Following agentscope-java's journal layer: how intent and completion records close the crash window, and where idempotency keys actually stop helping."
featured: false
series: agentscope
seriesOrder: 6
---

一个带副作用的工具调用，只做状态快照是救不回来的。原因不是快照不够快、不够全，而是**快照记录的是“我是什么状态”，而不是“我对外做过什么、做完没有”**。崩溃恰好发生在“请求已发出”和“结果已确认”之间，这段时间里的事实，快照结构里根本没有位置放。

这篇讲清楚三件事：为什么二值思维会出错、两段记录怎么补上那个空档、以及幂等键在其中的真实作用边界。

---

## 一、一个具体的失败

Agent 接到指令：“帮我从 A 账户转 500 到 B 账户。”

它决定调用 `transfer` 工具，参数是 `{from: A, to: B, amount: 500}`。请求发出去了。然后进程被 OOM killer 杀掉。

重启之后，运维面对的是这样一份日志：

```
state/checkpoint      # 快照，记录此刻状态
tool/dispatch  T1     # 我要调 transfer，参数如下
```

没有 `T1` 的结束记录。

现在必须做一个决定。两种朴素做法都错：

**做法一：当它没发生，重跑。** 如果上游其实已经扣款成功，这一跑就是第二次扣款。用户损失 500。

**做法二：当它成功了，跳过。** 如果上游其实失败了（比如在途请求被丢弃），用户以为转了，实际没转。这是资金账实不符。

问题的核心不是“日志不够详细”，而是**这两条路都是在猜**。而资金类操作不允许猜。

---

## 二、快照为什么在这里失效

先澄清一个容易搞错的点：**快照不是只在动作之后才拍的。**

在 `ToolExecutor.dispatchRecord` 里，第一件事就是拍快照：

```java
// ToolExecutor.dispatchRecord, L523-526
recorder.captureState(
        RuntimeContext.resolveAgentState(
                executionParam.getRuntimeContext(), executionParam.getAgent()),
        "before_tool");
```

也就是说，动作**之前**有快照，动作**之后**也会有快照。时序上没有缺口。

真正的缺口在**内容**上。快照存的是 `AgentState` 的 JSON：

```java
record Snapshot(long asOfSeq, String stateJson) {}
```

它记录的是“截至某个序列号，**我自己的状态**是什么样”。而在“决定调用”和“结果确认”之间，我自己的状态确实没变——因为业务状态还没变。变的是**外部世界**：银行那边的余额动了。

这就是关键的不对称：

| | 我们的状态 | 外部世界 |
|---|---|---|
| 请求发出前 | 未转账 | 未转账 |
| 请求发出后、结果确认前 | **未转账**（没变） | **可能已转账**（变了） |
| 结果事件到达后 | 已转账 | 已转账 |

中间那一行，`before_tool` 快照和“从未发起过”在内容上**完全无法区分**。快照记录的是自己的状态，不是外部世界的事实。它无法表达“我发出了一个可能已经生效的请求”。

另外两个可核对的细节，说明快照本身也不是可靠的事实来源：

- **状态没变就不写。** `captureState` 会比较序列化结果，与上次相同就跳过。所以“快照条数”不等于“动作次数”。
- **初始化到非空目标会直接抛异常**，而不是静默覆盖：

```java
// ThreadCheckpoints.initialize
throw new JournalException("Thread checkpoint destination is not empty");
```

快照的价值是**恢复加速**——让重放不必从第一条事件开始。它不适合当真相源，这一点和崩溃无关，是结构决定的。

---

## 三、转折点：状态不是两种，是三种

接受“快照救不了”，下一步是承认一件反直觉的事：**工具调用的结局有三种，不是两种。**

1. **确定成功** —— 有请求记录，也有可确认的结果
2. **确定未发生** —— 连请求记录都没有
3. **结局未知** —— 有请求记录，但没有结果；或者有结果，但执行详情标明“外部效果无法确认”

第三种是大多数人漏掉的。它不能被归到前两种里的任何一个，因为：

- 归到“成功”，可能钱没转
- 归到“失败”，可能钱转了

一旦承认第三态，整个设计就变了：不再是“怎么重放”，而是“**怎么在不确定的时候不动作**”。

这就是 fail closed 的含义——不是失败后重试，而是在无法判断时**拒绝继续**。

---

## 四、补上空档：意图与完成两段记录

既然快照只能记结果，就在结果之外单独记一笔“意图”。

```java
// ToolExecutor.dispatchRecord, L512-544（节选）
recorder.captureState(state, "before_tool");

recorder.append(
        "tool/decision",
        Map.of("toolCallId", toolCall.getId(), "decision", "allowed"));

return recorder.record(
        "tool/dispatch",
        Map.of(
                "toolCallId", toolCall.getId(),
                "actionId", recorder.actionId(toolCall.getId()),
                "name", toolCall.getName(),
                "returnDirect", returnDirect,
                "arguments", arguments));
```

执行完之后再补一条：

```java
// ActionObservations, L76-84（变量名做了简化）
recorder.record(
        status == STARTED ? "action/start" : "action/end",
        payload);
```

于是同一件事在日志上有两条记录：**意图**和**完成**。恢复时把两者配对，就能得出三态：

| 日志形态 | 判定 |
|---|---|
| 有 dispatch，有结果且可确认 | 确定成功 |
| 有 dispatch，无 end | 未知 |
| 有 dispatch，end 但执行详情为 UNKNOWN | 仍是未知 |
| 有 dispatch，end 状态为 INTERRUPTED | 仍是未知 |
| 两者都没有 | 确定未发生，可安全重跑 |

这里要区分两个容易混的字段：

- `ToolResultState`：`SUCCESS / ERROR / INTERRUPTED / DENIED / RUNNING / SUSPENDED`——**没有 UNKNOWN**
- `ToolExecutionDetails.Outcome`：包含 `UNKNOWN`，通过 `result.hasUnknownOutcome()` 读取

也就是说，**“UNKNOWN”不是调用状态，而是执行详情里的一句声明**：调用方明确表示“外部效果无法确认”。这两者必须分开看，否则会照着 `ToolResultState` 去找一个不存在的枚举。

注意第三、四行：**有结束记录也不一定是确定的。** 这时候“有 end”这个事实会误导人。代码里对应的判断是：

```java
// JournalProjection, L85-93
if (result.hasUnknownOutcome()
        || uncertain.contains(id)
                && result.getState() == ToolResultState.INTERRUPTED) {
    uncertain.add(id);
    results.remove(id);
} else {
    uncertain.remove(id);
    results.put(id, result);
}
```

那个 `results.remove(id)` 值得停一下：它表达的是“**之前认为成功过，但现在证据推翻了它，所以要撤回**”。这是很多实现漏掉的一步——一旦进了成功集合就再也出不来。

---

## 五、顺序即不变量

两段记录能成立，靠的是一条顺序约束：

> **意图没落盘成功，就不允许发请求。**

这条约束把“扣了钱但查不到记录”这个最坏情况直接排除了。因为如果记录失败，请求根本没发出，那么“没有记录”严格等价于“没有发生”。

代码里的落实方式是把记录和请求串成一条链，记录完成才执行：

```java
// ToolExecutor, L440-446（节选）
dispatchRecord(recorder, executionParam, toolCall, mergedInput, tool.isReturnDirect())
        .then(Mono.defer(() -> invokeTool(tool, executionParam)))
```

反过来，如果先发请求再记录，就出现了无法判定的窗口：请求可能成功了，但记录没写下来，恢复时你看到的是“无记录”，于是判为“未发生”，重跑，重复扣款。

所以这不是“日志写得早一点比较好”的工程习惯，而是**逻辑正确性的前提**。

同样地，`state/checkpoint` 出现在 dispatch 之后，也不会清空未知集合。快照只重置快照引用、清空验证和扩展数据，不动未知集合：

```java
// JournalProjection, L62-69
case "state/checkpoint", "state/initialized",
     "migration/baseline", "state/restored" -> {
    checkpoint = event;
    verifications.clear();
    extensions.clear();
    // 注意：uncertain 不清
}
```

这个设计意图很明确：**新的快照不代表旧的悬案结案了。**

---

## 六、恢复不是重放，是拦停与对账

有了三态，恢复流程就应该是：

1. 投影日志，得到状态和未知集合
2. 未知集合非空 → **拒绝启动**，一个工具都不执行
3. 运维去权威源查证（银行流水、按幂等键查单）
4. 查到结果 → 写一条对账事件，带已解决的调用 ID 和结果
5. 再次启动，未知集合已清空，正常继续

代码里第 2 步是这样落地的：

```java
// InvocationRecorder 构造, L159-162
if (!initial.uncertainToolCalls().isEmpty())
    throw new JournalException(
            "Explicit reconciliation required for unknown tool outcomes: "
                    + initial.uncertainToolCalls());
```

而第 4 步的对账入口，类注释本身就是一句设计声明：

> Explicit operator reconciliation, never automatic re-execution of an uncertain side effect.

对账时会校验你提交的结果集必须**恰好覆盖**未解决集合（单条对账则要求是未解决集合的子集），并且结果必须已验证：ID 必须与原调用一致、不能是 suspended、也不能是 unknown。这是在防止“随便填一个结果糊过去”。

```java
// ThreadRecovery.reconcile
throw new IllegalArgumentException("Supply exactly the unresolved tool outcomes");
// ...
throw new IllegalArgumentException(
        "Reconciliation requires a verified result for the original call");
```

很多人会问：为什么不干脆自动恢复？因为自动恢复的前提是“我知道该做什么”，而未知态的定义就是“我不知道发生了什么”。**在信息不足时自动执行，等于把不确定性放大成资损。**

---

## 七、幂等键的真实作用边界

到这里容易产生一个误解：既然有幂等键，重跑不就行了？

幂等键确实是对的方向，但它有两个严格前提，缺一个就失效：

**前提一：键必须稳定且可持久化，不是随机、也不是内容哈希。**

随机 UUID 每次重试都变，等于没有幂等。内容哈希会随参数微调失效——金额从 `500` 变成 `500.0`，键就变了，上游认不出是同一次操作。

**前提二：键在重试时能被读到。**

所以键必须和意图一起落盘。这也是为什么“先记录意图”和“幂等键”是同一件事的两面，而不是两个独立优化。

### 一个必须承认的坑：键可能静默变空

代码里取操作 ID 的方式是：

```java
// InvocationRecorder
public String actionId(String toolCallId) {
    return actionIds.getOrDefault(toolCallId, "");
}
```

查不到就返回**空字符串**，不报错，也不阻断流程。这意味着 `tool/dispatch` 记录里的 `actionId` 可能是个空串。

如果上游把这个字段直接当幂等键用，后果比“没有键”更糟：**所有调用会撞成同一个键**，第二次转账可能被当成第一次的重复请求而静默吞掉。这正好是本篇主题的另一种形态——多个字段缺失时，系统不会报错，只会安静地做错事。

所以这一条不能只靠“记得传”，得有校验：`actionId` 为空时拒绝发起带副作用的调用。

### 幂等键到底保证了什么

在满足前提的情况下，幂等键带来的保证是：

> **不是保证只发一次，而是保证只生效一次。**

这个区别很重要。网络不可靠，重发是常态；但上游按幂等键去重，重复请求只会返回第一次的结果，不会二次扣款。这也是为什么工程上“幂等键 + 有界重试”比“事后查证”更可靠——查证在请求仍在途时会查空，重试就重复了。

需要说明的是：这一节的前两个前提和最后这句结论，是通用的工程判断，不是上面那个代码库的实现细节。读源码时能把机制和判断分开，才不会把建议当成事实。

---

## 八、五种常见错误做法

| 做法 | 为什么错 |
|---|---|
| 崩溃后用快照恢复，就认为完事了 | 快照没有未知态，中间那段窗口被静默跳过 |
| 未知调用直接重跑 | 非幂等操作会重复生效 |
| 未知调用问用户要不要重试 | 用户不是权威源，等于把重复扣款的决定权交给信息最不完整的人 |
| 有 `end` 就认为成功 | 执行详情可能是 UNKNOWN，状态可能是 INTERRUPTED |
| 新快照写入就认为旧悬案结案 | 快照不重置未知集合，悬案要显式对账才关闭 |

---

## 九、落地清单

设计或评审一个可恢复的 Agent 运行时，按这几条对：

- [ ] 副作用调用前先落意图记录，记录失败就不发请求
- [ ] 意图记录带稳定操作 ID，且 ID 为空时**拒绝执行**，不能静默降级
- [ ] 完成事件带结局状态，能表达 UNKNOWN / INTERRUPTED
- [ ] 投影层维护三态，并且允许“成功被推翻”
- [ ] 未知集合非空时 fail closed，拒绝启动
- [ ] 对账入口要求提交恰好覆盖未解决集合，且结果已验证
- [ ] 快照与事件流并存：事件流做真相，快照做恢复加速
- [ ] 状态写入带版本号，冲突有明确策略，冲突计数进监控

---

## 十、怎么把这件事讲清楚

如果有人问“工具执行到一半崩了怎么办”，别一上来讲两段记录。先给出那个反直觉的结论：

**这时候你并不知道它成没成，而且查自己的状态也查不出来。**

对方接受了“有一种结局叫不知道”，后面的机制才有落点。接着按这个顺序讲：

- **先拆掉快照的错觉。** 快照动作前后都拍了，但它记的是我自己的状态，不是外部世界发生了什么。所以崩溃后看到的 `before_tool` 快照，和“从没发起过”在内容上一模一样。
- **再给两段记录。** 发起前记一笔意图，结束后记一笔结果，恢复时配对，才能分出三种结局。
- **补上那条顺序约束。** 记录没落盘就不发请求。这一条把“扣了钱但查不到”直接排除掉，不是习惯问题，是正确性前提。
- **说恢复动作。** 不确定就不启动，去权威源查，写对账事件，再放行。
- **最后说边界。** 幂等键能兜住重发，但要稳定、要能读到；键为空时必须拒绝执行，否则所有调用会静默撞成同一个键。

如果只能留一句：**快照记录的是“我是什么”，事件记录的是“我做过什么、做完没有”。涉及外部副作用时，后者才是唯一能救命的东西。**

---

**可核对信息**：文中代码与行号基于 agentscope-java 仓库 `main` 分支 2026-12-14 的抓取结果。涉及文件：

- `agentscope-core/src/main/java/io/agentscope/core/tool/ToolExecutor.java`（`dispatchRecord` L512-544）
- `agentscope-core/src/main/java/io/agentscope/core/observation/ActionObservations.java`（L76-84）
- `agentscope-core/src/main/java/io/agentscope/core/journal/JournalProjection.java`（L62-93）
- `agentscope-core/src/main/java/io/agentscope/core/journal/InvocationRecorder.java`（构造 L159-162、`actionId`）
- `agentscope-core/src/main/java/io/agentscope/core/journal/ThreadRecovery.java`
- `agentscope-core/src/main/java/io/agentscope/core/journal/ThreadCheckpoints.java`
- `agentscope-core/src/main/java/io/agentscope/core/message/ToolResultState.java`

行号会随 main 分支变动，核对时以类名和方法名为准。
