# 实践课 3｜Pi Agent 源码安装与编译

GitHub：`CirnoNine9`；姓名拼音：ZhongXiao；第 26 组。

小组源码来自 [WeLikeVibeCoding/pi-hunnu-2026](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)，实验检出 `main` 的 [4349e62](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52)，课程版 Pi 为 **1.5.2**。

## 实验环境与源码版本

Windows 已有 Node.js 24.11.1、npm 11.6.2、Git 2.45.1。[检出和版本信息](../02/README.md#1-获取小组源码)。Windows 直接安装工作区依赖时，npm 在访问本地链接时报 `UNKNOWN lstat`。因此改在**同一台电脑已有的 Ubuntu WSL** 中，重新检出同一提交，把 Node 和依赖放在专用目录，不改系统软件。

## 配置、安装、编译

根 `package.json` 的 `engines.node` 声明了 Node 版本约束；`scripts.build` 是根目录执行 `npm run build` 的入口，依次进入各模块构建。实践安装参数为 `npm install --ignore-scripts`，跳过安装依赖时自动触发的生命周期脚本。随后显式执行 `npm run build`。

![实际根 package.json 的配置摘录](images/package-config.png)

安装和完整构建的退出码均为 **0**。构建生成 84 个 bundle 文件。随后单独调用 bundled、unbundled 两个入口，均返回 **1.5.2**。npm 显示依赖审计提示，未改动课程锁定版本。

![真实安装和编译日志，以及两个 CLI 的版本复查](images/build.png)

## 从这份源码启动

在 WSL 中用这份仓库产出的 `packages/coding-agent/dist/cli.js` 启动 Pi（随后只增加了实践 04 的两条诊断日志）。问“只回答 2+3 的结果”，GPT-6 Luna 实际回答 `5`。本次用 WSL 的直接 Node 命令，而不是 Windows 版 `.bat`。源码入口适合开发和修改时检查执行路径，`dist/bundle/cli.js` 可用于验证打包后的运行结果。

![从课程源码构建的 Pi 交互截图，显示 Pi 1.5.2 和回复 5](../04/images/direct.png)