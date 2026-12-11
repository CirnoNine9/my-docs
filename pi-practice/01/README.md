# 实践课 1：Pi Agent 安装与使用

- 姓名拼音：ZhongXiao
- GitHub：CirnoNine9，第 26 组
- 环境：Windows，Node.js 24.11.1，npm 11.6.2，Pi 1.5.2
- [课程要求](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/01-Pi-Agent-start.md)

## S1｜安装与启动

Pi 安装在练习目录中，没有全局安装。启动后，顶部显示版本 `v1.5.2`，底部显示工作目录 `practice-01`。

![Pi 版本、工作目录和已加载扩展](images/s1-startup.png)

## S2｜登录后完成一次模型对话

通过 `/login` 登录 OpenAI Codex，选择该提供方下的 GPT-6 Luna。发送“什么颜色、什么形状？”，模型读图后回复“红、黄、绿、蓝色，圆形”。

曾误选 `openai` 提供方并遇到 401。登录后仍需在 `/model` 选择 `openai-codex` 下的模型，切换后请求成功。对话截图见 S5。

## S3｜切换模型与思考级别

从 `openai-codex/gpt-6-luna` 切换到 `openai-codex/gpt-6.1-terra`；随后将 Terra 的思考级别从 `medium` 切到 `off`。切换模型和思考档位本身不需要向模型发请求。

- [切换前：GPT-6 Luna](images/s5-clipboard-result.png)
- [模型切到 Terra，思考为 medium](images/s1-startup.png)

![Terra 的思考切为 off](images/s3-thinking-off.png)

## S4｜用 @ 引用文件

在 Pi 中用 `@add.js` 引用练习目录下的文件，询问 `add(2, 3)` 的结果。界面显示了 `read add.js`，返回值是 `5`。

![引用 add.js 与实际回复](images/s4-file-read.png)

## S5｜从剪贴板粘贴图片

把 Chrome 图标复制到剪贴板，再粘贴到 Pi。界面显示了由剪贴板生成的 `pi-clipboard-….png` 和读图过程；回复识别出图标的颜色和圆形轮廓。

测试原图：

![Chrome 图标原图](images/s5-original.png)

![粘贴图片后的输入、工具记录与模型回复](images/s5-clipboard-result.png)

## S6｜安装并试用扩展

从 [Pi Packages](https://pi.dev/packages/pi-copy-message) 选用 `pi-copy-message@4.0.19`，它可以把当前会话的消息复制到剪贴板。运行 `pi install npm:pi-copy-message@4.0.19`。npm 给出了 Node 版本警告，但安装命令成功；重新打开 Pi 后，启动信息的 `[Extensions]` 列出了该扩展。

![扩展的安装输出](images/s6-install.png)

第一次在空会话调用复制命令时，Pi 提示没有可复制的消息。用 `/resume` 回到读取 `add.js` 的会话，再运行 `/copy-message latest`，界面确认复制了助手消息 `5`。

![扩展已加载并成功复制消息](images/s6-copy.png)

PPT Skill 为选做，本次未做。
