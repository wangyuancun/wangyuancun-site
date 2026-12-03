---
title: "Agent 是怎么一圈一圈转起来的：一次工具调用的完整旅程"
date: 2026-12-02T20:00:00+08:00
summary: "一句「查订单再查物流」，框架里其实转了好几圈。顺着 AgentScope-Java 的 ReActAgent，看循环骨架、流式碎片的聚合，以及工具结果怎么被送回上下文。"
tags: ["Agent", "AgentScope", "ReAct", "源码"]
wechatUrl: "https://mp.weixin.qq.com/s/DF_MWcIxElxTY5jq5Ti-fg"
cover: /images/blog/react-agent-loop/cover.png
titleEn: "How an Agent Loops: The Full Journey of One Tool Call"
summaryEn: "One request to check an order and its shipment makes the framework iterate several times. Following AgentScope-Java's ReActAgent: the loop skeleton, how streaming fragments become one tool call, and how results get written back into context."
featured: false
series: agentscope
seriesOrder: 4
---

「帮我查一下订单 A1024，再看看物流到哪儿了。」

你对 Agent 只说了这么一句话，几秒后答复来了。中间发生了什么？很多人的答案是：调了一次大模型，模型调了工具，然后给出答案。

真实过程没这么干脆。模型往往要调好几次：想一步，调个工具，看看结果，再想下一步；查订单和查物流谁先谁后、是不是两个都查，事先说不准。而且模型的输出是切成碎片传过来的，得先拼起来才能执行；工具的结果还得「送回去」，模型才知道接下来该干嘛。

驱动这一切的，是一个循环。这篇文章顺着 AgentScope-Java 的 `ReActAgent` 把这一圈讲清楚：为什么 Agent 框架都要写成循环，一次工具调用又是怎么从碎片走到结果回灌的。

## 为什么是个循环，而不是一次调用

先想一个问题：收到「查订单，再查物流」这句话时，框架能不能提前安排好整个流程——先调模型、再调查订单工具、再调查物流工具、最后再调模型收尾？

不能。原因有两个：

**第一，下一步做什么，运行前不知道。** 模型看完订单结果，可能直接去查物流；也可能发现订单号不存在，先反问用户；还可能顺手再调一个「查用户信息」。走哪条路，得看到每一步的结果才知道。

**第二，一共转几轮，运行前也不知道。** 你不知道每次查询的结果有没有达到要求，自然没法提前写好「本轮结束」。

所以框架只能边跑边判断，这就决定了它的骨架是一个循环：

![图 1：外壳只跑一遍，内核是一个循环](/images/blog/react-agent-loop/react_loop_skeleton.png)

在 `ReActAgent` 里，这个循环的骨架大致是这样（[源码](https://github.com/agentscope-ai/agentscope-java/blob/aeeb3fd18/agentscope-core/src/main/java/io/agentscope/core/ReActAgent.java)）：

```java
// executeIteration(iter)：每一轮做什么
reasoning();                    // 问模型：接下来怎么办？
if (isFinished(...)) return;    // 模型说不用调工具了，收尾
acting();                       // 模型要调工具，执行
return executeIteration(iter + 1); // 拿着结果，进入下一轮
```

`reasoning` 负责问模型，`acting` 负责执行工具，执行完回到 `executeIteration(iter + 1)`，一圈接一圈。终止有两个出口：正常情况靠 `isFinished`——模型不再发起工具调用，说明它认为信息够了；兜底靠 `maxIters`——转到上限就强制收尾，防止死循环。

那循环外面这层「壳」是干嘛的？一次 `call()` 进来，要走 `callInternal → buildAgentStream → runLifecycle → doCall`，最后才到循环。这一串只跑一遍，管的是并发排队、状态保存、事件流、优雅关停、埋点——这些事跟「转几圈」无关，属于每次调用都一样的横切能力，所以放在外面。

记住这个分层：**外壳管「这一次调用」，内核管「一圈一圈地转」。** 想给 Agent 加新能力（比如上下文压缩），更合适的做法是挂到中间件上，而不是改循环本体。

## 模型说「我要调工具」时，到底输出了什么

循环的骨架清楚了，再看每一圈里最重要的动作：工具调用。

模型想调工具时，输出的不是一句自然语言「我想查订单」，而是一份结构化的请求。在 AgentScope-Java 里，这份请求是 `ToolUseBlock`（[源码](https://github.com/agentscope-ai/agentscope-java/blob/aeeb3fd18/agentscope-core/src/main/java/io/agentscope/core/message/ToolUseBlock.java)）：

```java
private final String id;      // 这次调用的唯一编号
private final String name;    // 调哪个工具
private final Map<String, Object> input; // 参数键值对
private final String content; // 流式原始内容，不是执行参数
private final ToolCallState state; // 调用状态
```

五个字段里，真正执行只需要 `name + input`：调哪个工具、带什么参数。那 `id` 是干嘛的？

想象模型一轮里发起两次调用：查订单 A1024、查订单 A2048。两个调用的 `name` 一模一样，都是 `query_order`。等两条结果先后回来，框架怎么知道哪条结果对应哪次调用？只能靠 `id`——它是这一次调用的唯一编号，结果身上带着同一个编号，才能精确配对。`id` 就像数据库表的主键，不负责「是什么」，只负责「是哪一条」。

`content` 容易误会成参数，其实它是流式传输时的原始文本，执行时真正传给工具的是 `input` 这个 Map。为什么还留着它，跟下面要说的碎片拼接有关。

### 麻烦在于：这份请求是切碎送到的

模型的输出是流式的，像打字机一样一段一段往外吐。一次工具调用到达框架时，不是完整的一块，而是若干碎片：第一片带来 `id`，第二片带来工具名，第三片、第四片各带来一半参数。

如果每来一片就执行一次，参数都不全，调用必然出错。所以中间必须有一层，把碎片攒起来、拼完整，再交给执行环节。这层就是 `ToolCallsAccumulator`（[源码](https://github.com/agentscope-ai/agentscope-java/blob/aeeb3fd18/agentscope-core/src/main/java/io/agentscope/core/agent/accumulator/ToolCallsAccumulator.java)）：

![图 2：流式碎片聚合成一次完整调用](/images/blog/react-agent-loop/react_toolcall_assembly.png)

它要解决的第一个问题是**分组**。得先说为什么必须分组：

模型一轮里可能并行发出好几个工具调用，比如「查订单」和「查物流」。这些调用的碎片**混在同一个流式通道里到达**，按顺序排下来是：

```
查订单的片头 → 查订单的参数片 → 查物流的片头 → 查物流的参数片 → 查物流的参数片
```

如果不分组，所有碎片的 id、name、input 会被合并成一坨：`查订单` 的名字配了 `查物流` 的参数，两个调用全废了。所以必须按调用边界把碎片隔开，每组对应一个完整的 `ToolUseBlock`。

分组规则按「到达的是什么碎片」来触发，每种碎片对应一种归法：

| 到达的碎片 | 特征 | 归到哪 |
|---|---|---|
| ① 调用片头（有 id） | `id` 非空 | 按 `id` 归 |
| ② 调用片头（没 id 但有真实 name） | `id` 空、`name` 非占位非空 | 按 `name:` 前缀归 |
| ③ 续传碎片 | `name` 是占位符 `__fragment__` 或空串 | 归给「上一个」 |
| ④ 兜底（连 name 都空） | `id` 和 `name` 都没 | 按到达序号 `index:` 归 |

关键在续传碎片那行说的「归给上一个」怎么定位。Accumulator 一直记着一个变量 `lastToolCallKey`，但这个变量**只在新调用片头到达时才更新**（也就是表格前两种情况）。续传碎片那行只是读它，不写它。所以两个并行调用的实际到达序列是这样的：

```
① 调用 A 片头(id=call_1) → 按 id 归 → key="call_1" → lastToolCallKey="call_1"
② 调用 A 续片(name=__fragment__) → 归给上一个 → 复用 "call_1" → 不变
③ 调用 A 续片(name=__fragment__) → 归给上一个 → 复用 "call_1" → 不变
④ 调用 B 片头(id=call_2) → 按 id 归 → key="call_2" → lastToolCallKey="call_2"
⑤ 调用 B 续片(name=__fragment__) → 归给上一个 → 复用 "call_2" → 不变
```

两个你关心的边界问题都靠这个机制解决了：

- **碎片会不会被拆散**：续传碎片的 `name` 是占位符或空串，永远不会落到兜底，只会归给上一个 `lastToolCallKey`，不会另开一组。
- **边界会不会串组**：`lastToolCallKey` 只在新调用的片头更新，流式协议保证同一个调用的碎片连续到达（不会 A 的续片跑到 B 的片头之后），所以 B 的续片自然归 B，不会串到 A。

还有一个必须诚实说的风险：如果两次调用**名字相同且都没 id**（比如两次都调「查物流」），表格第 ② 种情况会把它们归到同一个 key，两套参数会被合并成一组，那就真串了。框架在这条路径上没有后置拆分逻辑。

但这个风险几乎不会踩中——主流模型 API 原生格式都带 id，AgentScope 各家的响应解析器直接从原生响应里抽，表格第 ① 种情况总能先命中。第 ② 种情况是留给老旧/非标接口的极端兜底，承认有撞名风险。所以表格里 ① 优先于 ② 不是「设计选择」，而是「靠上游格式保证不出事」的现实依赖。

续传碎片为什么不会自己新开一组？因为响应解析器会把它们的 `name` 标成占位符 `__fragment__` 或空字符串，绝对不会是 `null`。只有当 `name` 是真 `null` 时才会落到兜底另开一组——那样就是响应解析器出 bug 了。

第二个问题是**合并**。同样得先说为什么要合并：

工具执行时，传入的是一个完整的参数表（`input` Map），所有 key-value 必须齐——少任何一个，工具可能直接报「参数缺失」。但模型流式吐参数时，同一个调用的参数可能被切成好几片：第一片只带了 `orderId`，第二片带了 `userId`。如果每片到了就直接拿去执行，要么报参数不全，要么只执行了一半就出错。所以同一组内，必须把所有碎片的参数攒到一起。

攒的时候不能用替换——第二片不能把第一片整个覆盖掉，不然 `orderId` 就丢了。只能逐个 key 地往同一个 `input` 里添，越攒越全。

与此同时，每片的原始文本也会按顺序接起来，存进 `content`。等这一轮结束，再把这段接好的文本完整解析一遍——如果之前哪片的参数没解析全，还能从这里补回来。简单说：`input` 是随时能用的参数，`content` 是留着备查的原始原料。

那要攒到什么时候才算「好了」？不是某片参数刚好闭合就算，而是**等这一轮模型输出结束**。一轮可能有好几个并行调用，框架等整条响应收尾时才做最终构建：参数能解析成合法 JSON 的，才算可执行；如果输出被 token 上限截断、参数拼不成 JSON，就给这次调用打上「畸形」标记，后面 `acting` 筛掉的就是这种调用。

## 执行，和最容易被忽略的「回灌」

前面 Accumulator 拼出来的 `ToolUseBlock`，到了 `acting` 才会真正面对执行。但 `acting` 不是「拿着参数调工具」这么简单，它有三段流水线，而且每段失败都不走下一段，直接产出一个 `ToolResultBlock`：

![图 3：一次工具调用的完整旅程（含 acting 内部三阶段）](/images/blog/react-agent-loop/react_full_journey.png)

三条入路、同一个出口：畸形参数在第 ① 段就被筛掉（状态 ERROR），权限没过在第 ② 段被拒绝（状态 DENIED），只有干净的调用才走到第 ③ 段交给 Toolkit——而 Toolkit 执行失败也照样产出 ERROR，和前两段的失败**走同一个出口**。

请求拼完整了，谁来执行？不是 `ReActAgent` 自己。它不认识任何具体工具，执行统一交给 **Toolkit**（工具注册表 + 执行入口）：

```java
// dispatchToolCalls 里，真正执行的一行
activeToolkit.callToolsWithCallback(toolCalls, ...);
```

Toolkit 按 `name` 找到工具、拿 `input` 当参数、执行后返回结果。新增一个工具，注册进 Toolkit 就行，循环代码一行不用动。

### 失败了，也要告诉模型

现在问一个设计问题：工具执行抛异常了，框架应该终止整个循环，还是把失败也包装成结果、继续转？

AgentScope 选了后者。失败会变成一个 `ToolResultBlock`，状态标为 `ERROR`，错误类型、能否重试放在 `metadata` 里，照常走后面的流程。

为什么？如果失败不回灌、循环照常转，模型不知道上一轮发生了什么，很可能把同样的错误调用再发一遍——循环就白转了。只有让模型看到「刚才那步失败了、原因是这个」，它才有机会换参数、换工具，或者向用户解释。**失败不是循环的终点，是下一轮的输入。**

### 结果怎么「送回去」

这就引出了整条链上最容易被忽略的一步。看结果处理的开头两行（`applyToolResult`）：

```java
Msg toolMsg = ToolResultMessageBuilder.buildToolResultMsg(updatedResult, toolUse, getName());
// ...
state.contextMutable().add(resultMsg); // 追加进对话上下文
```

为什么结果是「追加到上下文」，而不是「直接返回给模型」？

因为**模型本身没有记忆**。它不会记得上一轮自己发起过什么调用，更不会凭空收到工具结果。每一轮 `reasoning`，框架都要重新拼一份请求发给模型，这份请求里有什么，模型才知道什么。所以工具结果必须先变成一条消息、写进对话上下文，下一轮拼请求时随历史一起发过去，模型才看得到。

所谓「回灌」，本质就是这句话：**把结果写成历史，让下一轮看得到。**

## 把整条链串起来

从头到尾串一遍：

模型无记忆，下一步和轮数都不可知——所以要有循环，每轮把历史重新发给它。模型想调工具，输出的是流式碎片——所以要有 Accumulator 分组、合并，拼出完整的 `ToolUseBlock`。请求拼好后交给 Toolkit 执行，成功失败都变成 `ToolResultBlock`。结果写回上下文，下一轮模型才看得到，如此一圈一圈，直到它认为信息够了（`isFinished`），或者撞到兜底上限（`maxIters`）。

下次再看到「Agent 调了一下工具」，希望你想到的是这一整条链，而不是一个黑盒。

---

**可核对信息**：文中代码与行号基于 agentscope-java 的 commit `aeeb3fd18`（2026-12-01），可在 [官方仓库](https://github.com/agentscope-ai/agentscope-java) 核对。涉及类：`ReActAgent`、`ToolUseBlock`、`ToolResultBlock`、`ToolCallsAccumulator`，均在 agentscope-core 模块。
