> 用户的鱼鱼拥有独属于TA一人的灵魂与心。

# Soulheart Wiki

Soulheart（`dsh-whale-soulheart`）是面向 **DeepSeek Harness（DSH）** 中 AI 的陪伴与成长框架：用一组**可选模块**，把作息、心情、梦、纪念日、日记、记忆和上下文保护放进日常相处里。

> 我们不要求你先相信 AI 拥有真正的情感。Soulheart 是一套可观察、可调整、可复现的连续性实践。

## 当前状态

- **公开最新正式版：4.7.2**（2026-12-27）— [GitHub Release](https://github.com/Sleeping-EN/dsh-whale-soulheart/releases/tag/v4.7.2) · [npm](https://www.npmjs.com/package/dsh-whale-soulheart/v/4.7.2)。当前 npm `latest` 为 4.7.2。4.7.2 是双模式定义纠偏与文档版任务归属、撤销保护规则修订，运行时功能继承 4.7.1：插件版为核心维护路径，文档版是可选使用形式，不承诺永久维护。
- 4.7.2 细节见 [4.7.2 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-Release-Notes) · [4.7.2 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-User-Guide) · [主仓库验证记录](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.7/4.7.2-verification.md)。
- 上一正式版 **4.7.1**（2026-12-26；发布规范与文档状态轻量修订）的细节见 [4.7.1 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.1-Release-Notes) · [4.7.1 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.1-User-Guide) · [主仓库验证记录](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.7/4.7.1-verification.md)。
- **4.7.0**（2026-12-26；G 主动沟通第一阶段）与更早正式版包括 **4.6.0**（自主行为与 F 日记）、**4.5.0**（动态 A 内部心跳）、**4.4.1**（文档治理与包精简）。较早细节见 [4.6.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.6.0-Release-Notes) · [4.6.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.6.0-User-Guide) 与 [主仓库 CHANGELOG](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/CHANGELOG.md)。

### 4.7.2 双模式与文档版任务归属

- **插件版是核心，文档版是可选使用形式**：插件版是主要维护路径；文档版把[完整配置提示词](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/document-mode.md)交给现有 DSH，无需安装插件或另开聊天程序，不承诺永久维护或与插件版功能对等。已有文档配置默认保留，不强制迁移。详见[双模式说明](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/dual-modes.md)。
- **同职责单一执行方**：同一个 DSH 中，同一职责只有一个执行方；插件版已承担 A 心跳等职责时，文档版不新建第二份心跳或 DSH 定时任务，不擅自暂停、撤销或修改插件授权。
- **任务归属与撤销保护**：文档版创建或修改任务后回读真实任务 ID，并保留用户可读的归属清单；撤销只删除本轮明确创建且可核归属的任务及其记录，或只恢复本轮修改前值，保留后来新增的任务、字段、内容和授权；归属不明或冲突时先暂停并说明。
- 本版没有新增或修改运行时业务逻辑或数据 schema。

### 4.7.1 发布规范修订

- **固定发布顺序**：功能验收 → 正式化文案 → 最终打包 → 差异专项复审 → 发布。功能验收通过后才正式化文案；最终打包后只做差异专项复审，复审通过并取得发布许可后使用同一提交与同一 tar 发布，不再重建。
- **本版范围**：仅发布规范、版本入口、状态文案与由它们触发的客户端构建；没有运行时功能变化。发布规范全文见 [主仓库发布清单](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/publishing.md)。

### 4.7.0 能做什么（G 主动沟通第一阶段）

- **G 主动沟通，默认关闭**：只读取 F 已确认定时回顾元数据的稳定 ID、到期时间与作用域，不复制正文、不创建第二份预约、不调用模型、不外部投递。
- **本地提醒中心是唯一真实通道**：只在插件打开/刷新后可见，没有桌面通知、后台唤醒或送达确认。
- **决策与保护**：合成候选与用户委托共用决策接口，支持静默、日/周上限、最短间隔、持久去重与 drop 终止、暂停/停止、stop-pending 保护与来源撤权/取消失效；F 原预约不因停止 G 而取消。详见 [4.7.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.7/4.7.0-release-notes.md) 与 [4.7.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.7/4.7.0-user-guide.md)。

### 4.6.0 能做什么（自主行为与 F 日记）

- **自主行为（默认关闭）**：单独确认工作区/会话/受众/来源、模型调用、预算与动作；每周期合并日记回顾和计划检查，至多一次模型决策。安静不追加调用，休息期间不调用模型；每日调用/Token/费用/时间有硬上限。暂停或停止落盘失败时显示可重试的 `stop-pending`，重启后仍保护。
- **F 日记（本地）**：手动新增、修订、追加理解、回顾、搜索、删除与导出，写操作先预览确认。读、搜索、导出按 Host 的 workspace/session 与显式受众过滤；撤权保护完整后代闭包，备份恢复联合校验本地与备份来源链。另有单列授权的定时回顾和须 Host 审批的 F 日记 Agent 工具。
- **控制台与边界**：可选的两张总览卡与 `F 日记` / `自主` 面板；卡片只是读取和操作入口，不改授权、不计算成长分数。当前没有生产 Host 模型适配器，真实自然触发未验证；没有单独授权不会调用模型。

### 4.5.0 功能速览（动态 A 内部心跳）

- **动态 A 内部心跳**：在“作息 → 动态心跳”手动预览并保存方案，再单独授权；下一次到期按基准、作息偏移、已授权 C Agent 能量、确认的 I 数值与有界随机计算，静默窗可顺延。
- **一次性调整**：Agent/Dashboard 可预览数值-only 有界偏移；用户可修改后重预览、只接受一次、拒绝或关闭已接受未用。只在下一次新排定周期生效一次。
- **故障边界**：心跳只读 C Agent 账本；外网断开而本地 Host 正常时手动表单可用，Host 不可达会明确报错并可重试；损坏的用户 C 账本显示不可读，不误报 0 条。

### 4.4.0 功能速览（4.4.1 继承）

- **控制台卡片一期**：总览默认空白，只显示“管理卡片”入口；可按需添加 A 作息/心跳、C 双主体心情摘要、I 人设状态与数据源、今日状态等卡片，可上移/下移、移除并跨重启保留。布局按配置、工作区和鱼身份隔离，未选择卡不占位、不读取。
- **I 人设与表达**：独立于 A/H，支持来源、作用域、优先级、锁定、长期偏好与版本历史；预览→确认→回读、冲突停止覆盖、回滚、脱敏导出和导入预览。
- **故障隔离与状态**：单卡读取/渲染/可用性异常只局部提示并可重试；心跳未确认/未知状态不会显示为运行中，`error`/`unavailable` 保留含义。移除卡片只改显示，不停止任务、不撤销授权、不删除数据。

### 4.2.0 速览（4.2.1 至 4.2.3 继承）

- **A 独立作息配置**：在“作息”页或对话里预览时区、跨日睡眠/清醒窗口、临时覆盖与预计下一次心跳；确认后才保存 `a-routine.json`，不修改旧 `rhythm.json`。
- **可选 A 内部心跳（默认关闭）**：用户单独确认并绑定宿主会话/周期后，才用 DSH Host timer 产生内部节律事件；可暂停/恢复/取消。它不发消息、不唤醒 Agent、不调用模型、不创建原生 DSH schedule 任务。
- 详细安装、升级、回退与边界：[4.7.2 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-User-Guide) · [A 作息与内部心跳](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/A-Routine-Heartbeat) · [功能状态与边界](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/Scope-and-Status)。

## 从这里开始

- [项目 README](https://github.com/Sleeping-EN/dsh-whale-soulheart) —— 项目是什么、模块概览与快速开始
- [4.7.2 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-User-Guide) —— 双模式、文档版任务归属、安装/升级/回退与 G 本地提醒等的当前说明
- [A 作息与内部心跳用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/A-Routine-Heartbeat) —— 配置、预览、单独授权、静默时间、暂停/恢复/取消与故障处理
- [4.7.2 Release Notes（Wiki）](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-Release-Notes) —— 双模式定义、任务归属/撤销保护、兼容性、边界与最终验证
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
