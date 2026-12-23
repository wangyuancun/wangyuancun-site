---
title: "为什么模型每轮看到的，都不是你以为的那份历史？"
date: 2026-12-23T11:10:00+08:00
summary: "上下文不是历史本身，而是每一轮按目的、状态和预算重新组装的请求视图。顺着 canonical 状态、Purpose 和 ContextManifest，看清每轮模型到底拿到了什么。"
tags: ["Agent", "AgentScope", "上下文工程", "源码"]
wechatUrl: "https://mp.weixin.qq.com/s/eUufpE9LWjERWaD9ziwndg"
cover: /images/blog/context-history/cover.png
titleEn: "Why the Model Does Not See the History You Think It Sees"
summaryEn: "Context is not the history itself. It is a request-specific view assembled for each model call from canonical state, workspace materials, and a token budget. Follow the build process through Purpose and ContextManifest."
featured: false
series: agentscope
seriesOrder: 7
---

> 上下文不是历史本身，而是每一轮根据当前目的、状态和预算，从会话历史及相关材料中重新装订出来的一本材料。装订可以裁、可以重排，但请求级裁剪不应该悄悄改写账本。

全文约 5000 字，阅读大约需要 12 分钟。

写第一个 Agent 时，几乎所有人都会写下同一行代码：把到目前为止的整份对话记录、工具输出和中间状态，原封不动地全量发给模型。这一步在 demo 里几乎总是灵验的，于是它被保留下来，直到某一天会话变长、工具变多、账单变贵，问题才以一种迟到的、结构性的方式浮出水面。

**把状态和视图混为一谈，是长任务 Agent 最常见的错误来源之一。**

这里有两个必须分开的东西。**canonical 状态**（可理解为“会话内相对权威的账”）：本文示例代码里那个叫 `AgentState` 的状态对象（只是本文的命名，不同实现的叫法各不相同），存着这次会话的消息历史、任务状态、计划状态等，随着执行过程不断追加或更新，是这次会话里相对权威的记录。**请求视图**（可理解为“这一轮模型实际看到的材料”）：模型在一次调用中真正收到的输入，它由上下文构建器根据当前目的、窗口预算和来源优先级重新组装出来。

## 一、全量发送，会以四种方式坏掉

假设每次调用模型时，都把那份会话状态（代码里写作 `AgentState.context`）原样全量发过去，常见问题有四类。

**第一，撑爆窗口。** 以一次 40 轮的会话、约 80 次工具调用、单次调用窗口 20 万 token 为例（此为估算，非实测数据；token 可粗略理解为模型计费与计算窗口用的字数单位），到第 40 轮时，历史累计可能已达约 12 万 token。这意味着每问一句，都要把一部中篇小说重新递一遍。窗口是固定的，超过上限后就可能被截断，甚至直接触发 API 报错。

**第二，成本失控。** 每轮都把全部历史重发一遍，输入 token 随轮数线性增长，而输出可能只有几百 token。**钱主要花在重复发送旧材料上。** 以上述估算为例，第 40 轮的单次输入成本可能是第 1 轮的数十倍。

**第三，判断被污染。** 第 3 轮工具查到的旧数据，到第 30 轮可能已经过期。如果它仍留在历史里，且没有清晰的时间、来源和失效判断，模型就可能把它当成当前事实。历史越长，干扰项越多，回答质量可能下降。

**第四，不分调用场合。** 同一个 Agent 跑一次任务，模型会被叫很多次：决定下一步的主推理、把长历史压成摘要的压缩、给旧材料做摘要的摘要——每次要看的材料并不相同。全量发送把同一份历史送给每一次调用，从不管这一次是为了什么目的。同一次任务、同一份历史，不同目的需要的材料并不一样。

这几个问题不一定“依次”出现，也可能同时发生。短会话里一个超大工具结果就可能先把窗口撑爆；轮数很多、但每轮新增内容很短的会话，窗口不一定先爆，成本问题反而会先暴露。**窗口看的是单次请求的峰值，成本看的是逐轮重发累积的总量，两个数不是一回事。**

## 二、canonical 状态与请求视图：两个必须分开的东西

| **维度** | **canonical 状态** | **请求视图** |
|---|---|---|
| 定位 | 会话内相对权威的状态与材料 | 这一轮模型实际看到的输入内容 |
| 存在哪 | `AgentState.context` 及相关结构化状态 | 一次模型调用的入参 |
| 是否被请求级裁剪改写 | 不应被请求级裁剪直接改写 | 每轮都可能裁剪、重排、替换 |
| 谁在改 | 执行过程更新，可能追加事件，也可能更新任务/计划状态 | 由上下文构建器生成 |
| 生命周期 | 会话或任务级 | 一次模型调用 |

**请求级裁剪不应直接改写 canonical。** 这是全文最需要记住的一处限定。

## 三、一间档案室

AgentState 像一间档案室。里面有这次对话的原始材料、任务卡片、计划状态等，随着执行过程不断累积或更新，但不会在每次汇报后被清空。

每次调模型，相当于老板临时叫你进会议室汇报。你不能把档案室整体搬进去，只能做四件事：

1. 从档案室里挑出这次相关的材料；
2. 按顺序排好，比如先背景、再历史、再当前问题；
3. 页数超出预算时，砍掉次要内容；
4. 装订成一本递过去。

这本装订好的材料，就是模型这次的输入。

汇报完再留一张清单：“这次带了哪些材料、估算多少 token、哪些被省略、有没有被裁、构建是否成功”。这就是上下文清单 ContextManifest（一份记录本轮请求视图构成的结构化清单），用来在出问题时回答：“当时到底给了模型什么”。模型答偏了、任务状态丢了，或者这个月的花费突然变高，先翻的是这张清单，而不是从头猜。

**最关键的一句是：你在会议室里划线、裁剪的是复印件，不应把档案室里的原件撕掉。** 换成直白的话说：把这一轮要递出去的材料装订成册时，你可以截断、丢弃、调整顺序，但改的只是这一轮的“复印件”，也就是请求视图；档案室里的原件，也就是 canonical 状态里的消息历史和任务状态，不该在这一步被顺手改动。

如果某个任务状态确实需要更新，比如待办从三项变成两项，那应该另走一次明确的“写状态”操作，由专门负责改状态的接口来做，而不是在组装请求视图时捎带完成。前者留得下记录，后者最难查——本来只想少发一点材料，却把档案室里的原件也改了。

![图1 从档案室到会议室的组装流程](/images/blog/context-history/fig1-assembly-flow.png)

## 四、代码里的四个设计决定

前面的档案室比喻，落在代码上是四个必须分开的动作。先看映射表，每一条都回答“不做这个会怎样”。

| **代码里的动作** | **解决的问题** | **档案室里的哪一步** |
|---|---|---|
| `List.copyOf` | 直接在原件上裁，裁的是 canonical；必须先有副本 | 取复印件，不在原件上动笔 |
| `resolveAgentState` | 状态从全局取会串号；每次请求各自一份才安全 | 走进这次该进的那间档案室 |
| `ProjectionSnapshot` | 消息一压缩，任务/计划状态也跟着没了；要单独抓一份便签 | 把便签也一起带走 |
| `WorkspaceContextMaterials` | 工作区材料不属于对话历史，混在一起会被裁掉或混乱 | 从别处调来的那叠资料 |

**但有一个前提：每次调模型，先得知道“这一轮是为了什么”。**

同一个 Agent 跑一次任务，模型不止被调用一次，至少有三种场合。**主推理**：决定下一步做什么，要看对话、任务约束、工具说明和工作区材料。**压缩**：历史太长时，让模型把旧对话浓缩成一段摘要，它只需要看被压缩的那段和哪些内容必须保留的规则，不必搬整个会话。**摘要**：给一段旧材料写摘要，比如早先某次工具返回的一大段内容，它要看那段旧材料，但不需要完整的工具说明清单。

**Purpose** 参数就是在组装前先敲定这件事——同一个 `AgentState`，因为 `Purpose` 不同，组装出来的视图不一样。视图不同，不是因为数据变了，是因为目的变了。

![图2 同一个 AgentState，三种 Purpose 装出三种视图](/images/blog/context-history/fig2-three-purpose-views.png)

现在来看四条设计决定，每条先讲问题和做法，再给一小段代码佐证。

### 决定一：先抄一份列表，再动刀

如果只是记下“指向同一个列表”（代码里叫“别名”），后面一裁剪、一重排，改到的就是 canonical 里那份原件。`List.copyOf` 是先另起一份新列表再动手：裁的是复印件，伤不到原件。

```java
// HarnessContextBuilder.compile L106-108
List<Msg> original = state == null
    ? List.of()
    : List.copyOf(state.contextMutable());
```

这里 `state.contextMutable()` 取的是 canonical 里那份可变列表的引用，但紧接着 `List.copyOf` 就造出了一个新的、与原件独立的列表。后面的排序、裁剪、替换，全在这份新列表上做。

### 决定二：状态从这次请求里取，不从全局取

一个服务常常同时跑着好几个会话。状态如果放在一个全局共享的地方，A 会话刚写的，B 会话可能就伸手拿了去——也就是“并发串号”。`resolveAgentState` 的做法是：从这次请求自己的上下文 `RuntimeContext` 里，取出那份 `AgentState`。每次请求一份状态，谁也碰不到谁。

```java
// HarnessContextBuilder.compile L104
AgentState state = RuntimeContext.resolveAgentState(rc, agent);
```

这还有一个前提：`RuntimeContext` 本身确实是按请求隔离的。

### 决定三：消息能压缩，便签不能丢

“还有三个待办没做”“当前处于计划模式”这类状态并不写在对话里。如果只带一份消息列表，一压缩它们也跟着没了。所以 `ProjectionSnapshot` 在消息之外，单独把任务上下文和 Plan 模式状态抓一份带走。

```java
// HarnessContextBuilder.compile L110-116
ProjectionSnapshot snapshot = state == null
    ? null
    : new ProjectionSnapshot(
        state.getTasksContext() == null ? null : state.getTasksContext().snapshot(),
        state.getPlanModeContext() != null && state.getPlanModeContext().isPlanActive(),
        state.getPlanModeContext() == null ? null : state.getPlanModeContext().getCurrentPlanFile()
    );
```

### 决定四：工作区材料单独取

`WorkspaceContextMaterials` 不放 `AgentState.context`，而是从 `RuntimeContext` 里另取——它是本轮调用上下文里能解析到的资源，不属于对话历史，本轮用到时再取，没用上就不占 token。

```java
// HarnessContextBuilder.compile L118-122
WorkspaceContextMaterials materials = rc.get(WorkspaceContextMaterials.class);
List<ContextItem> workspace = materials == null
    ? List.of()
    : List.copyOf(materials.items());
```

### 把代码和四条决定一起看

完整的 `compile` 方法把这四步串在了一起。下面这段代码可以对照前面四条决定来读：`resolveAgentState`（决定二）取状态，`List.copyOf`（决定一）造副本，`ProjectionSnapshot`（决定三）抓便签，`WorkspaceContextMaterials`（决定四）取工作区材料。

```java
// HarnessContextBuilder.compile L204-215
AgentState state = RuntimeContext.resolveAgentState(rc, agent);

List<Msg> original = state == null
    ? List.of()
    : List.copyOf(state.contextMutable());

ProjectionSnapshot snapshot = state == null
    ? null
    : new ProjectionSnapshot(
        state.getTasksContext() == null ? null : state.getTasksContext().snapshot(),
        state.getPlanModeContext() != null && state.getPlanModeContext().isPlanActive(),
        state.getPlanModeContext() == null ? null : state.getPlanModeContext().getCurrentPlanFile()
    );

WorkspaceContextMaterials materials = rc.get(WorkspaceContextMaterials.class);

List<ContextItem> workspace = materials == null
    ? List.of()
    : List.copyOf(materials.items());
```

代码里 `state == null ? List.of() : ...` 这类写法是判空——取不到就按空列表处理。认得出四步对应关系就够了，不必逐行细读。

原料齐了以后，再进入排序、优先级、预算裁剪和最终组装。来源也不一定只有这三类，常见还包括工具说明、技能目录、当前时间、权限约束、动态检索结果等。

## 五、出问题时，你答得出当时给了模型什么

第三章末尾留了一张 ContextManifest，说它是每次装订后留的发货单——“这次带了哪些材料、估算多少 token、哪些被省略、有没有被裁、构建是否成功”。现在来看它在代码里怎么落的地，以及出问题时怎么救你。

**这件事的价值，先说清楚：上下文工程最难的往往不是“怎么裁”，而是“出问题之后，能不能说清楚当时给了模型什么”。** 有了清单，至少能回答那一轮的五个问题：来源里有没有目标材料、是被省略了还是本来就没取、估算多少 token、有没有发生裁剪、构建是否成功。不必回放整个会话去猜。

### 正常路径：每轮都写一份

`compile` 完成后，会往 `RuntimeContext` 里写一份 `ContextManifest`，再交给 `observe` 上报。它不是一个复杂的结构，就是一份把这一轮组装的主要来源、估算 token 和裁剪情况记录下来的清单。

### 失败路径：失败也留痕，不留空白

如果组装过程中任何一步抛了异常，`doOnError` 会立刻构造一份“失败版清单”，token 记为 `-1`（失败时估不出有效值），状态记为 `build_failed`，然后同样写回 `RuntimeContext` 并上报。

```java
// 简化：失败路径清单（正常路径与它对称）
.doOnError(error -> {
    ContextManifest failed = new ContextManifest(
        callId,
        purpose.name(),
        modelName,
        "harness-context-v2",
        -1,            // token=-1：失败路径估不出有效值
        -1,
        "unavailable",
        false,
        0,
        List.of(),
        List.of(),
        "build_failed"   // 失败状态
    );
    rc.put(key, failed);
    observe(failed);
});
```

### 清单里最少要回答的五个问题

| **字段** | **回答什么** |
|---|---|
| 来源列表 | 这一轮取了哪些来源（消息、便签、工作区材料等） |
| 估算 token | 正常时有值，失败时 `-1` |
| 被省略项 | 哪些来源或条目没有进入最终视图，以及省略原因 |
| 是否裁剪 | 是否发生了预算裁剪 |
| 构建状态 | `build_success` / `build_failed` |

三个月后有人问：那一轮模型为什么没看到那份附件？翻出那一轮的清单就能看到——来源里有没有它、是被省略了还是本来就没取、省略原因是什么。清单不记录原始内容（那会带来新的成本和隐私问题），但记录 ID、数量、来源或原因，足够定位方向。

## 六、三个常见误解

**误解一：上下文工程 = prompt 拼接。** 拼接只是最后一步。真正的难点是“从哪些来源取、按什么优先级、超了砍谁、砍完之后模型还缺不缺关键信息”。

**误解二：上下文工程 = 截断。** 截断只是最粗暴的一种裁剪。直接砍掉最早的几轮，可能正好砍掉任务目标和约束。更稳妥的做法是分层：结构化状态单独快照保底，消息按预算裁剪，大工具结果卸载成摘要、文件引用或可检索索引。如果工具结果被卸载成文件，还需要配套机制：摘要、路径或引用 ID、检索入口、按需读取工具、权限控制和时效性判断。否则只是把 token 省下来，模型后面也用不上。

**误解三：反正有压缩，前面随便塞。** 压缩不是免费午餐。如果是模型摘要式压缩，通常会额外产生一次模型调用、成本和延迟；即便是规则裁剪，也需要设计和计算成本。上下文工程的目标应是尽量少依赖压缩兜底，而不是把压缩当作无限兜底。

## 七、边界与不确定性

有些边界需要在收束前集中承认。canonical 中哪些内容不可变、哪些内容可更新，是系统设计问题：事件日志可以只追加，任务状态、计划状态却往往会被更新，因此不能笼统说“canonical 永不变化”。`List.copyOf` 通常只能保证列表层面的快照，如果 `Msg`（消息对象）本身可变，还需要不可变消息模型或深拷贝，不能只靠这一行解决所有别名问题。

`WorkspaceContextMaterials` 虽从 `RuntimeContext` 获取，但仅凭这一点不能绝对推出它“不常驻会话状态”，它也可能来自请求级缓存、共享引用或外部加载器。失败路径下 token 数可能是 `-1`，并不能回答“当时用了多少 token”；“哪些被省略”通常也只能记录 ID、数量、来源或原因，而不是把原始内容全部写进日志，否则可能带来新的成本和隐私问题。

## 八、这套设计在评审会上怎么讲

被问到“每次调模型前，你怎么决定给它看什么”，按这个顺序讲六条：

1. 先区分两个东西：canonical 会话状态和请求视图。前者是会话内相对权威的记录，后者是每轮按目的生成的一次性输入。
2. 说明为什么不能直接发全量：窗口、成本、旧数据污染，以及不同调用目的需要不同视图。
3. 给来源：会话历史、工作区材料、任务/计划等结构化状态投影、工具或技能描述、动态检索结果。
4. 给一个关键约束：取结构快照，避免请求级裁剪改写状态；如果对象可变，要进一步保证不可变性。
5. 加一句可观测性：每次编译留下 ContextManifest，能回答“当时到底给了模型什么”。
6. 收束到设计边界：裁剪发生在请求视图层，canonical 状态要保持可审计、可恢复；至于哪些状态不可变、哪些可更新，取决于系统设计。

如果只有三分钟，可以照这样说：

“每次调模型之前，我们不把会话整包发过去，而是按这一轮的目的重新装订一份请求视图。它和 canonical 状态是两回事：一个是每轮生成的一次性输入，一个是会话里那份相对权威的记录，也就是档案室里的原件。

为什么不发全量？因为窗口会撑爆，钱主要花在逐轮重发旧材料上，旧内容会污染当下的判断，而且主推理、压缩、摘要这几种调用要的材料本来就不同。所以从五类来源里取：会话历史、工作区材料、任务和计划这类结构化状态的投影、工具与技能的描述、本轮的动态检索结果。

有一条约束不能破：请求视图怎么裁都行，但不能改到 canonical。列表先取结构快照；对象本身可变的，还要额外保证它不会被就地改写。每次编译还会留一份 ContextManifest，事后能回答‘那一轮到底给了模型什么’。

一句话收束：裁剪只发生在请求视图这一层，canonical 状态要保持可审计、可恢复；至于哪些状态不可变、哪些可更新，取决于系统设计。”
