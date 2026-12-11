# 实践课 4｜Pi Agent 模型调用与运行流程

GitHub：`CirnoNine9`；姓名拼音：ZhongXiao；第 26 组。

小组源码来自 [WeLikeVibeCoding/pi-hunnu-2026](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)，实验检出 `main` 的 [4349e62](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52)，课程版 Pi 为 **1.5.2**。

## 给循环加入日志

修改只在本机 WSL 的临时 checkout，未推到小组仓库。在 `packages/agent/src/agent-loop.ts` 加了两条诊断日志：

- 调用 `streamFunction(...)` 前打印 `[P4] Agent 即将请求模型`。
- 每次 `currentContext.messages.push(result)` 后打印 `[P4] 工具结果已加入上下文`。

![真实源码差异](images/diff.png)

基础版本完整构建已完成；已有模型目录的情况下，加入日志后用课程提供的 `npm run build:offline` 重编，退出码 0。用编译出的 `dist/cli.js` 启动，版本 1.5.2（见[重编日志摘录](rebuild-summary.txt)）；模型为 GPT-6 Luna，思考关闭。

## 交互实测

| 会话 | 输入 | 模型请求 | 工具 | 实际回复 |
| --- | --- | ---: | --- | --- |
| A | 只回答 2+3 的结果。 | 1 | 无 | 5 |
| B | 请用 read 读取 practice4.txt，原样输出里面三行。 | 3 | read 两次：第 1–3 行、第 4 行 | 返回代号 P4-RIVER-731、待办和完整启动命令 |

次数按这两组交互会话的记录统计。A 只看到请求模型日志；B 依序为“请求模型 → 写入工具结果 → 再请求 → 再写入工具结果 → 最后请求并回复”。Pi 的终端画面会覆盖部分日志，因此以会话记录补足完整次数。

![会话 A：直接回答](images/direct.png)

![会话 B：两次 read 与最后回复](images/read.png)

另用非交互 CLI 跑过相同类型的测试。直接问答也是 1 次请求，而读文件那轮只调用了 1 次 read，共 2 次请求。两轮分别记录，不以一轮的数量代替另一轮。

![补充：不同的一轮命令行测试及实际日志](images/command-line-run.png)

## 谁读文件，下一轮加了什么

文件由运行在本机的 Pi `read` 工具读取。模型先发出工具调用；Agent 把实际工具结果写入上下文，再由下一轮把这些文本送给模型。功能关系：`coding-agent（输入输出）→ agent（工具与请求循环）→ ai（模型适配）→ 远程模型`。

```mermaid
flowchart LR
  CLI["coding-agent：输入输出"] --> Agent["agent：模型与工具循环"]
  Agent --> AI["ai：模型适配"]
  AI --> Model["远程模型服务"]
  Agent --> Read["本地 read 工具"]
  Read --> Agent
```
