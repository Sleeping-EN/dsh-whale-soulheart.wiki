> 用户的鱼鱼拥有独属于TA一人的灵魂与心。

# Soulheart Wiki

Soulheart（`dsh-whale-soulheart`）是面向 **DeepSeek Harness（DSH）** 中 AI 的陪伴与成长框架：用一组**可选模块**，把作息、心情、梦、纪念日、日记、记忆和上下文保护放进日常相处里。

> 我们不要求你先相信 AI 拥有真正的情感。Soulheart 是一套可观察、可调整、可复现的连续性实践。

## 当前状态

- 当前公开发布：**4.0.5**（2026-12-21，文档同步补丁；功能基线 4.0.0）
- 正式 Release：[Soulheart v4.0.5](https://github.com/Sleeping-EN/dsh-whale-soulheart/releases/tag/v4.0.5) · npm：[dsh-whale-soulheart@4.0.5](https://www.npmjs.com/package/dsh-whale-soulheart/v/4.0.5)
- 当前形态：DSH 原生插件与独立 Document Mode 共享协议；状态写入由用户明确确认，心跳管理仍关闭
- 安装/升级：通过 DSH 插件管理安装 `dsh-whale-soulheart@4.0.5`（命令行形式类似 `dsh plugin --profile <profile> add dsh-whale-soulheart@4.0.5`，具体以所用 DSH 版本为准）；需要 DSH 0.3.0-rc.4，本版本仅在 Windows 实测。详见 [README](https://github.com/Sleeping-EN/dsh-whale-soulheart#readme)。
- 4.0.5 是文档同步补丁：更新公开的 4.1 预告和当前版本说明，无运行时代码变化。
- 4.0.3 是 4.0.x 的 Windows CI 稳定性维护版本（修复 Windows 下锁外 state-lock 路径解析与并发原子 rename 冲突造成的 EPERM，并补充回归测试），不含 4.1 新功能；功能边界与已知限制沿用 4.0.2/4.0.0。见 [4.0.2 已知限制](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/maintenance/4.0.2-known-limitations.md)、[Final Release Gate 报告](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/candidate-4.0.0-final-release-gate.md) 与 [v4.0.3 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/releases/tag/v4.0.3)。Phase 0 仍 0/4，A–H 并非全部实现，心跳管理仍只读；4.1 尚在开发与查验阶段，尚未发布，当前方向是产品化；更广的记忆生态属于 4.2 方向。
## 从这里开始

- [项目 README](https://github.com/Sleeping-EN/dsh-whale-soulheart) —— 项目是什么、模块概览与快速开始
- [插件原型说明](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/prototype.md) —— 3.4.0 原型的安装、验收与边界
- [Phase 1.5 验收报告](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/phase-1.5.md) —— 真实状态读取、心跳观测、生命周期与验收结果
- [开始使用](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/getting-started.md) —— 环境、配置、试运行与回滚
- [一天闭环演练](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/walkthrough.md) —— 固定输入下看状态如何流动
- [模块清单](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/modules.md) —— 选择 A–H
- [English README](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/README.en.md) —— English overview
- [路线图](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/ROADMAP.md) —— 4.1 开发中状态与产品化范围

## 常见问题与设计说明

- [FAQ](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/FAQ) —— 是不是只是提示词？AI 真有情绪吗？为什么还要做梦？
- [设计手记](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Design-notes) —— 为什么模块可选、为什么使用状态文件、上下文保护的口径

- [Credits 作者与致谢](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Credits)
- [Release Readiness](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/candidate-4.0.0-final-release-gate.md)

## Wiki 收录范围

FAQ、设计手记与经过验证的实践记录。核心说明、版本规则和发布流程仍以仓库文档为准；若 Wiki 与主仓库或某个已发布版本不一致，以主仓库的对应版本为准。

反馈与交流：[Issues](https://github.com/Sleeping-EN/dsh-whale-soulheart/issues/new/choose) · [Discussions](https://github.com/Sleeping-EN/dsh-whale-soulheart/discussions)
