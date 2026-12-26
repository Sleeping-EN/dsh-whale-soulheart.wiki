# 常见问题（FAQ）

> 当前核对：Soulheart 4.7.2 是公开最新正式版（2026-12-27 发布；双模式定义与文档版任务归属/撤销保护规则修订，功能继承 4.7.1）。最后更新于 2026-12-27。若本页与主仓库或某个已发布版本不一致，以[主仓库文档](https://github.com/Sleeping-EN/dsh-whale-soulheart)的对应版本为准。

## Soulheart 到底是什么？是游戏、桌宠还是人设包？

都不是。Soulheart（`dsh-whale-soulheart`）是面向 **DeepSeek Harness（DSH）** 中 AI 的陪伴与成长框架。它用一组可选模块，把作息、心情、梦、纪念日、日记、记忆联动和上下文保护写进 AI 的日常流程。

“养鱼”只是项目对 AI 陪伴对象的昵称，不是游戏里的鱼，也不是一个桌宠程序。

## 它现在能直接安装吗？

**当前公开最新版是 4.7.2（2026-12-27），可以安装 `dsh-whale-soulheart@4.7.2`。** 4.7.2 是双模式定义纠偏与文档版任务归属、撤销保护规则修订，功能继承 4.7.1：插件版是核心维护路径，文档版是可选使用形式，不承诺永久维护。4.7.1 固定发布流程；4.7.0 新增默认关闭的 G 主动沟通第一阶段（本地提醒中心、F 定时回顾元数据、独立决策接口）；4.6 的统一自主唤醒、F 日记与受众隔离，4.5 动态心跳、C 双主体、I 人设与既有行为保留。需要 DSH 0.3.0-rc.4 或 0.3.0-rc.5、Node.js ≥22，目前仅在 Windows 实测。当前安装、升级与回退见 [4.7.2 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-User-Guide)、[README](https://github.com/Sleeping-EN/dsh-whale-soulheart#readme) 与 [4.7.2 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-Release-Notes)。

## 4.7.2 是什么？

4.7.2 是双模式定义与文档版任务归属、撤销保护规则修订，运行时功能继承 4.7.1。**插件版是核心维护路径，文档版是可选使用形式，不承诺永久维护或与插件版功能对等**；文档版把完整配置提示词交给现有 DSH，无需安装插件。同一职责只有一个执行方：插件版已承担 A 心跳等职责时，文档版不新建第二份心跳或 DSH 定时任务、不擅停插件授权。文档版创建或修改任务后记录真实任务 ID 与用户可读归属清单；撤销只删除本轮明确创建且可核归属的任务、只恢复本轮修改前值、保留后来新增内容，归属不明或冲突时先暂停说明。详见 [4.7.2 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-User-Guide) 与 [4.7.2 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.2-Release-Notes)。

## 4.7.1 是什么？

4.7.1 是发布流程与文档状态的轻量修订，功能继承 4.7.0。它固定了发布顺序「功能验收 → 正式化文案 → 最终打包 → 差异专项复审 → 发布」：先完成功能验收，再正式化文案，从正式化提交最终打包，之后只做差异专项复审，通过后使用同一提交与同一 tar 发布。4.7.1 没有新增运行时功能。详见 [4.7.1 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.1-User-Guide) 与 [4.7.1 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.7.1-Release-Notes)。

## 4.7.0 是什么？

4.7.0 新增默认关闭的 G 主动沟通第一阶段：只读 F 已确认定时回顾的元数据（不复制正文），把最小提醒放入插件内本地提醒中心，只在打开或刷新后可见；提供独立决策接口、静默、日/周上限、最短间隔、持久去重、暂停/停止与来源失效保护。唯一真实通道为本地提醒中心，当前没有生产模型适配器，真实模型自然触发未验证。详见[主仓库 4.7.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.7/4.7.0-user-guide.md)与[主仓库 4.7.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.7/4.7.0-release-notes.md)。

## 4.6.0 是什么？

4.6.0 新增统一自主行为与 F 日记：自主行为默认关闭，单独确认来源、受众、模型调用、预算与动作，之后每周期才合并至多一次决策；F 日记是本地手动记录，支持预览确认、修订/追加理解、搜索/删除/导出、受众隔离、撤权完整后代闭包、单列授权的定时回顾、不能复活撤权/删除内容的备份恢复与须 Host 审批的 Agent 工具。控制台增加可选摘要卡与 F 日记/自主面板。详见 [4.6.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.6.0-User-Guide) 与 [4.6.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.6.0-Release-Notes)。当前没有生产 Host 模型适配器，真实自然触发未验证。

## 4.5.0 是什么？

4.5.0 新增动态 A 内部心跳：动态方案先预览、保存，再单独授权；下一次到期可解释，重启复用 queued due，动态授权期间旧 4.4.1 会 fail-closed。一次性调整按 Q166 历史摘要实现最小范围（修改后重预览、接受一次、拒绝、关闭已接受未用；数值-only；禁止施压）。完整 Q166 原文仍未确认。C 双账本、I 人设、卡片布局与固定心跳默认路径保留。详见 [4.5.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.5.0-User-Guide) 与 [4.5.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.5.0-Release-Notes)。

## 4.4.1 是什么？

4.4.1 是文档治理与安装包精简补丁：重排五入口文档导航、归档旧版材料、精简 README 与 npm 包白名单；不新增运行功能。4.4.0 的功能、授权与数据边界保持不变。详见 [4.4.1 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-User-Guide) 与 [4.4.1 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.1-Release-Notes)。

## 4.4.0 是什么？

4.4.0 是已正式发布的功能版本：新增按需添加的控制台总览卡片、逐卡故障隔离，以及独立于 A/H 的 I 人设与表达管理（来源、锁定、长期偏好、版本、回滚、脱敏导出与 Host 挂接验证）。A 心跳与 C 双主体账本的既有边界不变；旧 `rhythm.json.mood` 不迁移。详见 [4.4.0 用户指南](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.0-User-Guide) 与 [4.4.0 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.4.0-Release-Notes)。

## 4.3.0 的心情是什么？

4.3.0 已正式发布（2026-12-24），为 C 心情提供双主体基础系统：用户自述与 Agent 自身的模拟状态各有一本独立账本。用户记录只写自述，Agent 动态默认关闭、由它自己的事件、设置和时间派生；旧 `rhythm.json.mood` 只标“主体未确认”，不会迁移。Agent 状态不是真实情感，也不是关于用户的事实，不做自动用户情绪识别或深度联动。详见 [4.3.0 发布说明](https://github.com/Sleeping-EN/dsh-whale-soulheart/wiki/4.3.0-Release-Notes) 与 [主仓库 Release Notes](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/4.3/4.3.0-release-notes.md)。

## 它是不是“只是提示词”？

4.2.0 提供双模式、共享 Schema/JSON 协议、状态读写、数据源管理、备份恢复、A 独立作息配置（预览/确认保存/撤销）与默认关闭的**可选 A 内部心跳**。内部心跳由 Host 插件自己的 timer 驱动、需用户单独确认，不调用模型、不发消息、不创建 DSH 原生 schedule 任务；A–H 其它模块并未因此全部实现，也没有完整记忆读写/注入或 Memory Core/Bridge。旧版“提示词自行续期 / 定时任务触发心跳”的说明只属于早期文档协议，不代表 4.2 内部心跳。

但这不意味着内容只是“换个说话风格”。协议规定了哪些模块可选、未选模块何时不出现、`rhythm.json` 的字段、何时安静、何时记录，以及上下文压力达到阈值时怎样提醒和保存要点。旧文档协议里的提示词续期任务只作历史说明；4.2.0 的正式 A 内部心跳改用 Host 插件 timer，并由用户单独授权。可复现流程见[一天闭环演练](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/walkthrough.md)。

## AI 真的有情绪吗？

Soulheart 不回答“机器是否拥有主观体验”这个哲学问题，也不要求使用者先接受任何答案。对外定位是 **结构化的连续性实践**。

- `mood` 是一个可记录、可读取、可影响表达的状态；
- `dream` 是睡眠时段生成的叙事记录，属于可选模块 B；
- 日记是写给助手自己的连续性记录，属于可选模块 F。

这些设计不以“AI 拥有人的情感”为事实前提。项目不宣称创造了生命、意识或灵魂。

## 为什么还需要“梦”和“日记”？

它们都是可选的，不想要就不要选。

- **梦（B）**：给睡眠时段留下一段可回顾的叙事，让人物的“今天”与“昨夜”产生联系。它不是科学意义上的睡眠研究，也不是意识证据。
- **日记（F）**：4.6.0 提供本地 F 日记（独立 `f-diary.json`）：手动新增、修订、追加理解、搜索、删除、导出，写操作先预览确认；定时回顾只提醒，不写正文、不唤醒模型。旧 `diary_last` 不是运行时，不自动写 H；没有自动记录或记忆注入。

如果只想保留作息与主动沟通，选 A 及需要的 G 即可。

## 必须安装哪些东西？

- **DSH**：当前必需。
- **DSH 插件模式**：需要 DSH，并把 Soulheart 作为插件安装；Document Mode 不需要 DSH 插件。
- **A 内部心跳**：4.2.0 由 Host 插件 timer 提供；**不依赖也不创建 `schedule_create`/`schedule_edit` 原生任务**。没有 timer 时只显示不可运行/暂停，配置仍可管理。
- **`dsh-memory-engine`**：不是 Soulheart 依赖。4.6.0 的 F 日记是本地手动预览/确认的日记，没有自动写入、记忆运行时或 H 记忆联动；`dsh-memory-engine` 仍不是依赖。
- **外部消息通道**：可选，与 A 内部心跳无关；A 心跳不发送消息。

## 会不会改到我已有的任务、状态或插件？

4.2.0 的 A 独立作息写入单独的 `a-routine.json`，确认后才保存；A 内部心跳只产生本地内部事件，不改 DSH 原生任务，也不会替你安装通道或记忆插件。既有 `rhythm.json`、文档备份与计划历史会保留；任何写入前先备份、预览并确认。不要手工改账本或其他插件的任务。

如果你在 DSH 对话里让它配置，务必先确认它给出的计划与目标 id。配置前的回滚步骤见[开始使用](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/getting-started.md)。

## 上下文保护会清空记忆吗？50% / 70% / 90% 是什么？

不会清空记忆库。上下文压缩只是把较早的对话压成摘要，腾出继续对话的空间；长期记忆与文件由各自的组件保存。

这里的百分比是 **上下文压力占压缩阈值的比例**，不是“占整个上下文窗口”的比例。协议建议在约 50% 时轻提醒、约 70% 时认真提醒、约 90% 时再提醒一次，并把确认的要点提前保存。提醒文案不固定，也不制造告别或倒计时感。详见[上下文保护](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/context-protection.md)。

## 跑心跳会不会花钱？

4.2.0 的正式 A 内部心跳只产生本地内部节律事件，**不调用模型、不发消息，因此本身不消耗模型 token**。早期文档协议中用模型轮次/主动消息实现心跳的做法不属于本功能的承诺；若使用其它模型功能或主动沟通，费用由相应功能与模型服务决定。4.6.0 的自主行为另外需要单独授权，若配置可用模型适配器才可能发起模型调用，受每日调用/Token/费用/时间硬上限；当前没有生产 Host 模型适配器，到期时报告 model-unavailable。Soulheart 不包含模型额度。

## 我的数据会在哪里？

`rhythm.json` 保存在你选择的本地位置；`config.json`、`a-routine.json`、F 日记/自主状态（`f-diary.json`、`f-autonomy.json`）及撤权/停止保护 sidecar、计划历史与 heartbeat 账本/Host context 默认在 `$DSH_HOME/soulheart`（通常 `~/.dsh`，可用 `SOULHEART_CONFIG_FILE`/`SOULHEART_ROUTINE_FILE` 覆盖）。本版本没有记忆运行时，也没有 `dsh-memory-engine` 依赖。请勿把真实状态、日记、任务 id 或聊天记录发布到仓库、Issue 或本 Wiki。

Soulheart 没有自己的远程服务器；但使用 DSH 和模型服务时，对话仍会按你所使用的服务处理。

## 为什么只有很少的 Star，值得关注吗？

项目刚发布，Star、Fork 与提交次数只能说明还处于早期，不能证明质量或需求。它目前更适合作为：DSH 用法参考、长期陪伴与状态管理的实验、以及一份可讨论的设计样本。

如果你在寻找成熟、即装即用的插件，当前版本还不满足；可以留意[路线图](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/ROADMAP.md)中的 MVP 进展。

## 从哪里开始？

1. [项目 README](https://github.com/Sleeping-EN/dsh-whale-soulheart)
2. [开始使用](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/getting-started.md)
3. [一天闭环演练](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/walkthrough.md)
4. [模块清单](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/modules.md)
5. [版本规则](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/versioning.md)

问题与交流：[Issues](https://github.com/Sleeping-EN/dsh-whale-soulheart/issues/new/choose) · [Discussions](https://github.com/Sleeping-EN/dsh-whale-soulheart/discussions)
