> 用户的鱼鱼拥有独属于TA一人的灵魂与心。

# Soulheart Wiki

Soulheart（`dsh-whale-soulheart`）是面向 **DeepSeek Harness（DSH）** 中 AI 的陪伴与成长框架：用一组**可选模块**，把作息、心情、梦、纪念日、日记、记忆和上下文保护放进日常相处里。

> 我们不要求你先相信 AI 拥有真正的情感。Soulheart 是一套可观察、可调整、可复现的连续性实践。

## 当前状态

- **公开最新正式版：4.4.1**（2026-12-26）— [GitHub Release](https://github.com/Sleeping-EN/dsh-whale-soulheart/releases/tag/v4.4.1) · [npm](https://www.npmjs.com/package/dsh-whale-soulheart/v/4.4.1)。当前 npm `latest` 为 4.4.1。4.4.1 是文档治理与安装包精简补丁：五入口导航、历史档案、README 与包白名单精简；运行时功能、授权边界、C 双账本、I 人设与控制台语义继承 4.4.0。
- 4.4.1 细节见 [4.4.1 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-Release-Notes) · [4.4.1 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-User-Guide) · [主仓库 4.4.1 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.4/4.4.1-release-notes.md) · [主仓库验证记录](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.4/4.4.1-verification.md)。
- 上一正式版 **4.4.0**（2026-12-25；控制台卡片一期、逐卡故障隔离与 I 人设和表达管理）的细节见 [4.4.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.0-Release-Notes) · [4.4.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.0-User-Guide) · [主仓库验证记录](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.4/4.4.0-verification.md)。
- 更早正式版：4.3.1（2026-12-24，文档与版本一致性修复，功能基线继承 4.3.0）、4.3.0（2026-12-24，C 双主体基础心情）、4.2.3（2026-12-24，首页、视觉与维护流程）、4.2.2（2026-12-24，致谢）、4.2.1（2026-12-24，致谢）、4.2.0（2026-12-24，A 作息与可选内部心跳）；4.1.1 未单独发布，其修复随 4.2.0 交付。较早细节见 [4.3.1 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.3.1-Release-Notes) · [4.3.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.3.0-Release-Notes) · [4.2.3 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.2/4.2.3-release-notes.md) · [4.2.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.2/4.2.0-release-notes.md)。

### 4.4.0 功能速览（4.4.1 继承）

- **控制台卡片一期**：总览默认空白，只显示“管理卡片”入口；可按需添加 A 作息/心跳、C 双主体心情摘要、I 人设状态与数据源、今日状态等卡片，可上移/下移、移除并跨重启保留。布局按配置、工作区和鱼身份隔离，未选择卡不占位、不读取。
- **I 人设与表达**：独立于 A/H，支持来源、作用域、优先级、锁定、长期偏好与版本历史；预览→确认→回读、冲突停止覆盖、回滚、脱敏导出和导入预览。
- **故障隔离与状态**：单卡读取/渲染/可用性异常只局部提示并可重试；心跳未确认/未知状态不会显示为运行中，`error`/`unavailable` 保留含义。移除卡片只改显示，不停止任务、不撤销授权、不删除数据。

### 4.2.0 速览（4.2.1 至 4.2.3 继承）

- **A 独立作息配置**：在“作息”页或对话里预览时区、跨日睡眠/清醒窗口、临时覆盖与预计下一次心跳；确认后才保存 `a-routine.json`，不修改旧 `rhythm.json`。
- **可选 A 内部心跳（默认关闭）**：用户单独确认并绑定宿主会话/周期后，才用 DSH Host timer 产生内部节律事件；可暂停/恢复/取消。它不发消息、不唤醒 Agent、不调用模型、不创建原生 DSH schedule 任务。
- 详细安装、升级、回退与边界：[4.4.1 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-User-Guide) · [A 作息与内部心跳](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/A-Routine-Heartbeat) · [功能状态与边界](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Scope-and-Status)。

## 从这里开始

- [项目 README](https://github.com/Sleeping-EN/dsh-whale-soulheart) —— 项目是什么、模块概览与快速开始
- [4.4.1 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-User-Guide) —— 文档治理补丁、安装、升级、回退与 4.4.0 的 A/C/I 边界
- [A 作息与内部心跳用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/A-Routine-Heartbeat) —— 配置、预览、单独授权、静默时间、暂停/恢复/取消与故障处理
- [4.4.1 Release Notes（Wiki）](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-Release-Notes) —— 文档治理、安装包精简、补验与限制
- [4.3.0 Release Notes（Wiki）](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.3.0-Release-Notes) —— C 双主体心情、确认与删除备份边界、升级与回退
- [功能状态与边界](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Scope-and-Status) —— 已实现、实验性/研究、未来规划
- [README 的 4.2.0 Release Notes（历史）](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.2/4.2.0-release-notes.md)
- [开始使用（历史文档）](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/getting-started.md) · [一天闭环演练](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/walkthrough.md) · [路线图](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/ROADMAP.md)
- [模块清单](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/modules.md) · [English README](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/README.en.md)

## 常见问题与设计说明

- [FAQ](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/FAQ) —— 是不是只是提示词？AI 真有情绪吗？为什么还要做梦？
- [设计手记](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Design-notes) —— 为什么模块可选、为什么使用状态文件、上下文保护的口径
- [Credits 作者与致谢](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Credits)
- [Release Readiness（4.0.0 历史记录）](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/candidate-4.0.0-final-release-gate.md)

## 历史版本说明（保留）

- 4.0.5（2026-12-21）是当时的文档同步补丁，更新了 4.1 预告与版本说明，无运行时代码变化。
- 4.0.3 是 4.0.x 的 Windows CI 稳定性维护版本（修复 Windows 下锁外 state-lock 路径解析与并发原子 rename 冲突造成的 EPERM，并补充回归测试）。其功能边界沿用 4.0.2/4.0.0；见 [4.0.2 已知限制](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/maintenance/4.0.2-known-limitations.md) 与 [Final Release Gate 报告](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/candidate-4.0.0-final-release-gate.md)。
- 更早的 3.x 文档协议与 4.0.x 发布记录保留在[主仓库文档](https://github.com/Sleeping-EN/dsh-whale-soulheart/tree/main/docs)与 [CHANGELOG](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/CHANGELOG.md)。历史原文不再代表 4.2.0 的功能。

## Wiki 收录范围

FAQ、设计手记与经过验证的实践记录。核心说明、版本规则和发布流程仍以仓库文档为准；若 Wiki 与主仓库或某个已发布版本不一致，以主仓库的对应版本为准。

反馈与交流：[Issues](https://github.com/Sleeping-EN/dsh-whale-soulheart/issues/new/choose) · [Discussions](https://github.com/Sleeping-EN/dsh-whale-soulheart/discussions)
