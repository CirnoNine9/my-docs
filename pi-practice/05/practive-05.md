# 实践课 5｜Pi Agent 工具调用与会话恢复

GitHub：`CirnoNine9`；姓名拼音：ZhongXiao；第 26 组。

小组源码来自 [WeLikeVibeCoding/pi-hunnu-2026](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)，实验检出 `main` 的 [4349e62](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52)，课程版 Pi 为 **1.5.2**。 复用[实践 04 的交互记录](../04/practice-04.md#交互实测)，以真实读取 `practice4.txt` 的回合为依据。

## 图 1｜提问到工具调用的时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as Pi 界面／会话
    participant A as Agent
    participant M as 模型适配与远程模型
    participant R as 本地 read 工具
    U->>S: 请求读取 practice4.txt
    S->>A: onSubmit 经会话层进入 Agent.prompt
    A->>M: streamFunction：第 1 次请求
    M-->>A: 调用 read，读取第 1–3 行
    A->>R: read：offset=1，limit=3
    Note over R: 默认文件读取走 readLocalFileChunks 与 selectLinesFromStream
    R-->>A: 返回前 3 行
    Note over A: currentContext.messages.push(result)
    A->>M: 第 2 次请求，包含第 1 次工具结果
    M-->>A: 再次调用 read
    A->>R: read：offset=4，limit=1
    R-->>A: 返回第 4 行的结果
    Note over A: 再写入一次工具结果
    A->>M: 第 3 次请求，包含两次工具结果
    M-->>A: 回复前三行
    A-->>S: message_update 与 message_end
    S-->>U: 渲染回复
```

[可编辑图源](tool-sequence.mmd)。源码中的对应位置：[交互输入与渲染](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/coding-agent/src/modes/interactive/interactive-mode.ts)、[Agent.prompt](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/agent/src/agent.ts)、[循环与工具结果写入](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/agent/src/agent-loop.ts) 和 [read 工具](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/coding-agent/src/core/tools/read.ts)。

## 图 2｜恢复旧会话与新会话

使用同一个 GPT-6 Luna，两次都问：“请写出上次读到的完整启动命令。只用当前会话，不要调用工具。没有就只回答‘不知道’。”

```mermaid
flowchart TD
  A["旧会话已经读到启动命令"] --> B["退出，并用 -c 恢复旧会话"]
  A --> C["在 Pi 中用 /new 新建会话"]
  B --> D["恢复保存的提问、read 结果和旧回复"]
  C --> E["不带旧会话历史"]
  D --> F["用完全相同的提问，历史随本次请求提供给模型"]
  E --> G["用完全相同的提问，旧命令不在上下文"]
  F --> H["完整回答 npm run demo -- --profile river-731"]
  G --> I["回答 不知道"]
  H --> J["本次提问没有调用工具"]
  I --> J
```

[可编辑图源](session-compare.mmd)

- 退出后用 `-c` 恢复：可见旧会话的两次 read 和回复；这次直接答出 `npm run demo -- --profile river-731`，没有再读取文件。
- 在交互式 Pi 输入 `/new`：界面显示新会话已开始。同样的提问得到“不知道”，也没有读取文件。

![恢复旧会话，答出启动命令](images/restored.png)

![输入 /new 后，同样的提问得到不知道](images/new.png)

[另一次 CLI 对照日志](images/command-line-run.png)使用新进程作为对照，结论相同；上面两张才是操作 `-c` 与 `/new` 的界面实测。