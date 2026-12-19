# 常见问题（FAQ）

> 对应 Soulheart 3.4.0，最后核对于 2026-12-19。若本页与主仓库或某个已发布版本不一致，以[主仓库文档](https://github.com/Sleeping-EN/dsh-whale-soulheart)的对应版本为准。

## Soulheart 到底是什么？是游戏、桌宠还是人设包？

都不是。Soulheart（`dsh-whale-soulheart`）是面向 **DeepSeek Harness（DSH）** 中 AI 的陪伴与成长框架。它用一组可选模块，把作息、心情、梦、纪念日、日记、记忆联动和上下文保护写进 AI 的日常流程。

“养鱼”只是项目对 AI 陪伴对象的昵称，不是游戏里的鱼，也不是一个桌宠程序。

## 它现在能直接安装吗？

**可以安装 Phase 1.5 原型，但它不是完整插件。** 3.4.0 包含可安装的原生插件骨架、只读 Dashboard 与 Host 状态服务：通过 DSH 的插件管理安装本地目录，启用后侧栏会出现 Soulheart 入口，可读取真实 `rhythm.json` 并查询已有心跳任务。它不写入状态，不创建、续期或修改任务，也不读取记忆；读取失败时会明确显示错误，不使用默认状态。详见[原型说明](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/prototype.md)与[Phase 1.5 报告](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/phase-1.5.md)。

目前有两条入口：① 安装原型，只读查看真实状态、错误提示与心跳观测；② 把仓库放进工作区，让 DSH 助手照文档配置状态文件、提示词与专用定时任务。原型目前只读，不会替你完成第②步。完整插件 MVP 的范围见[路线图](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/ROADMAP.md)。

## 它是不是“只是提示词”？

3.4.0（Phase 1.5）已有可安装的插件骨架、只读 Dashboard、Host 只读状态服务与心跳任务查询，但仍没有状态写入、自动续期或 A–H 模块运行时。文档协议的工作方式仍由**提示词、状态文件、DSH 的定时任务与可选记忆工具**共同组成；原型目前不改写 `rhythm.json`，也不创建或修改任务。

但这不意味着内容只是“换个说话风格”。协议明确规定了：哪些模块可选、未选模块何时不出现、`rhythm.json` 的字段、何时安静、何时记录、如何续期自己的任务，以及上下文压力达到阈值时怎样提醒和保存要点。可复现流程见[一天闭环演练](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/walkthrough.md)。

## AI 真的有情绪吗？

Soulheart 不回答“机器是否拥有主观体验”这个哲学问题，也不要求使用者先接受任何答案。对外定位是 **结构化的连续性实践**。

- `mood` 是一个可记录、可读取、可影响表达的状态；
- `dream` 是睡眠时段生成的叙事记录，属于可选模块 B；
- 日记是写给助手自己的连续性记录，属于可选模块 F。

这些设计不以“AI 拥有人的情感”为事实前提。项目不宣称创造了生命、意识或灵魂。

## 为什么还需要“梦”和“日记”？

它们都是可选的，不想要就不要选。

- **梦（B）**：给睡眠时段留下一段可回顾的叙事，让人物的“今天”与“昨夜”产生联系。它不是科学意义上的睡眠研究，也不是意识证据。
- **日记（F）**：把当天的经历与感受写成连续性记录，便于之后回顾；它需要记忆工具 `memory_save`。

如果只想保留作息与主动沟通，选 A 及需要的 G 即可。

## 必须安装哪些东西？

- **DSH**：当前必需。
- **`schedule_create` / `schedule_edit`**：心跳功能必需；缺失时只能手动运行提示词。
- **`dsh-memory-engine`**：只有 F（日记）与 H（记忆联动）需要；它是独立的第三方插件，不是 Soulheart 自带。
- **外部消息通道**：可选。没有 QQ 等通道时，仍可在 DSH 会话内使用。

未安装 `dsh-memory-engine` 时，不要把 `memory_save` / `memory_recall` 或 F、H 的段落写进提示词。

## 会不会改到我已有的任务、状态或插件？

正常配置只会创建或修改 **Soulheart 专用**的定时任务与单独的 `rhythm.json`。项目文档要求：先备份，先说明计划；不要复用其他聊天／心跳任务的 id，不要改动其他任务、插件或配置。

如果你在 DSH 对话里让它配置，务必先确认它给出的计划与目标 id。配置前的回滚步骤见[开始使用](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/getting-started.md)。

## 上下文保护会清空记忆吗？50% / 70% / 90% 是什么？

不会清空记忆库。上下文压缩只是把较早的对话压成摘要，腾出继续对话的空间；长期记忆与文件由各自的组件保存。

这里的百分比是 **上下文压力占压缩阈值的比例**，不是“占整个上下文窗口”的比例。协议建议在约 50% 时轻提醒、约 70% 时认真提醒、约 90% 时再提醒一次，并把确认的要点提前保存。提醒文案不固定，也不制造告别或倒计时感。详见[上下文保护](https://github.com/Sleeping-EN/dsh-whale-soulheart/blob/main/docs/context-protection.md)。

## 跑心跳会不会花钱？

每次心跳都会触发一轮模型调用，因此可能消耗 token 或产生费用；费用取决于你的模型、服务商与 DSH 套餐。Soulheart 本身不包含模型额度，也不会代你付费。间隔越短，调用越频繁；请根据实际情况选择。

## 我的数据会在哪里？

`rhythm.json` 保存在本地工作区；记忆数据的位置与处理方式由 `dsh-memory-engine` 决定。请勿把真实状态、日记、任务 id 或聊天记录发布到仓库、Issue 或本 Wiki。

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