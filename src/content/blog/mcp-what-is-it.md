---
title: "MCP 到底是什么：让模型一次搞懂你有哪些工具"
date: 2026-12-01T08:30:00+08:00
summary: "MCP 用一个标准插座把模型和外部工具接起来。从 Host、Client、Server 的分工，到工具注册与调用的三个阶段，再逐段对上 AgentScope-Java 的真实代码。"
tags: ["MCP", "AgentScope", "Agent", "协议"]
wechatUrl: "https://mp.weixin.qq.com/s/bVcmMeJCxNuCc_u9Njonng"
cover: /images/blog/mcp-what-is-it/cover.png
titleEn: "What MCP Actually Is: Teaching a Model Which Tools You Have"
summaryEn: "MCP is the standard socket between a model and your tools. The Host, Client and Server roles, the three stages of registering and calling a tool, mapped onto AgentScope-Java's real code."
featured: false
series: agentscope
seriesOrder: 3
---

你做的应用想接 AI，让大模型帮你查公司内部的订单数据、调一下内部的审批系统。问题来了：模型不会用你的工具。

有人会说，那把这些逻辑教给模型不就行了？问题是，模型每换一家（或者同一个模型升级了），你都得重新教一遍。工具越来越多，模型越来越多，这事就失控了。

MCP 就是来解决这个问题的。

## MCP 是什么：一个标准插座

![图 1：MCP 是什么——没有它乱成一团，有了它一个标准插座](/images/blog/mcp-what-is-it/mcp-what-is.png)

看左边：没有 MCP 的时候，3 个模型想接 3 个工具，得连 9 条线，而且每条线的接法都不一样。多一个模型，就要把现有的每个工具各接一次；多一个工具，也要为每个模型各接一次。模型一换，全部重写。

看右边：有了 MCP，中间多了一个「标准插座」。工具按同一套标准接进插座，所有模型都能从这里取。模型换了，工具那边不用动。

插座两边各是谁，值得先对齐，不然后面容易混：**你的应用（框架）叫 Host，它在自己进程里持有一个 Client 对象，工具的提供方是远端的 Server。** 发现工具清单、建立连接、真正发网络请求的，都是 Client；模型只负责在注册好的工具里「选」——看到工具描述后，说一句「我要用订单查询」；真正拨过去、把结果收回来的，是 Client。

补两句边界：MCP 的原语不止 tools，还有 resources、prompts；底层是 JSON-RPC 2.0，传输层走 stdio 或 Streamable HTTP。**本文只聊 tools 这一条原语**，其余不展开。

再补一句，免得「插座」这个说法让人以为所有模型共用一条线：每个 Host 进程启动时都要自己连一次 Server，连接是各自独立的。MCP 固定的只是「怎么连、怎么拿清单、怎么调工具」这几步的写法，所以省下来的是每个模型都要重写的那份集成代码，连接本身省不掉。

## MCP 怎么干活：三个阶段

插上插座之后，Client 干的事分三步，用「工具箱」来想就清楚：

**第一步，插上去问清单。** Client 连上 Server，问一句「你能提供什么？」，拿回一张工具清单。这一步要联网，因为清单在对方那边。

**第二步，抄进工具箱。** 拿到清单后，Client 把上面的工具一个个注册到自己的工具箱里。这一步不联网——以后模型只看工具箱里的工具描述，不用每次都去问对方。

**第三步，要用时才拨。** 模型在回答用户问题时，如果判断需要某个工具，就输出「我要用订单查询」；这时 Client 才真的拨过去执行。这一步才联网。

顺带说一句：**注册通常只在启动时跑一遍；除非 Server 通知清单变了（MCP 协议有 `tools/list_changed` 通知），Client 才会再拉一次。** 不是每次调工具都重新连一遍。

## 落到代码：AgentScope-Java 是怎么做的

![图 2：AgentScope-Java 里 MCP 的注册与调用链路](/images/blog/mcp-what-is-it/mcp-lifecycle-code.png)

> 以下行号与代码片段基于 commit `5a90f3670`（2026-11-30），可到官方仓库核对。

上面说的三个阶段，在 AgentScope-Java 里对应真实的代码。先看那个「插座的一头」——`McpClientWrapper`（[源码](https://github.com/agentscope-ai/agentscope-java/blob/5a90f3670/agentscope-core/src/main/java/io/agentscope/core/tool/mcp/McpClientWrapper.java)）：

```java
// McpClientWrapper.java
public abstract class McpClientWrapper implements AutoCloseable {

    public abstract Mono<Void> initialize();                  // 连上
    public abstract Mono<List<McpSchema.Tool>> listTools();   // 拿清单
    public abstract Mono<McpSchema.CallToolResult> callTool(...); // 调工具
    public abstract void close();                             // 关闭
}
```

这是 **3 个协议动作（initialize 连上、listTools 拿清单、callTool 调工具）加 1 个关闭（close，来自 AutoCloseable 的生命周期）**——不是 4 个都对应交互阶段。它就是你应用里的 Client 对象。

整个注册流程串在 `McpClientManager` 的 `registerClient` 方法里（[源码](https://github.com/agentscope-ai/agentscope-java/blob/5a90f3670/agentscope-core/src/main/java/io/agentscope/core/tool/McpClientManager.java)）：

```java
return Mono.defer(wrapper::initialize)                  // 1. 连上
        .then(Mono.defer(wrapper::listTools))           // 2. 拿清单
        .flatMapMany(tools -> Flux.fromIterable(tools)) // 3. 遍历清单
        .filter(tool -> shouldRegisterTool(...))        // 4. 过滤
        .doOnNext(tool -> registerTool(claim, tool, options)) // 5. 逐个注册
        .then();
```

翻译成人话：连 → 要清单 → 一个一个过 → 该留的留下 → 逐个注册进工具箱。

这里的 `claim` 是 `registerClient` 传进来的 `ClientClaim`，代表这次注册的连接凭证，后面注册单个工具时会从它取 `clientName`。注册单个工具的 `registerTool` 方法里，关键一行是：

```java
registrationCallback.registerAgentToolWithMcpClient(
        tool, options.groupName(), clientName, presetParameters);
```

注意 `options.groupName()`——同一台 Server 上的工具，注册时都读同一个 `groupName`，所以来自同一个 Server 的工具默认都进同一个组。分组由注册时传入的 options 决定，不是 Server 给的。

## 三个常见误解

把前面零散提到、容易搞混的点，在这里一次说透：

**1. 注册 ≠ 调用。** 注册是启动时的事：连一下、要份清单、抄进工具箱，跑完就完了。调用是模型干活时才发生的——模型说「我要用订单查询」，Client 才真的发请求过去。两者是两码事。而且注册通常只跑一遍，Server 通知清单变更才会重拉，不是每次调用都重连。

**2. MCP 不是「又一个 AI 框架」。** 它不替代你的 agent 框架，是给框架接外部工具用的标准件。AgentScope-Java 用它接工具，换一个框架也能用同一个 Server——因为 Server 那边只认 MCP 这套标准。

**3. 模型只「选」，不「拨」。** 发现工具清单、建立连接、发网络请求的是 Client（Host 进程里的对象）。模型只看到注册后的工具描述，输出「我要用哪个工具」的意图；真正拨号、收发结果的是 Client。同理，把工具怎么分组也是 Host 这边的事，Server 只给一张扁平清单。

## 写在最后

MCP 真正的价值，不在于「又多了一个协议」，而在于：模型和外部业务能力之间，终于有了一个大家都认的标准插座。

在这之前，AI 想落地到真实业务系统，每接一个工具都得手写一遍集成，模型一换就前功尽弃。有了 MCP，工具方按标准接好一次，谁来都能用。这才是 AI 应用能真正嵌进业务流程的前提。

---

**可核对信息**：文中代码与行号基于 agentscope-java 的 commit `5a90f3670`，可在 [官方仓库](https://github.com/agentscope-ai/agentscope-java) 核对。
