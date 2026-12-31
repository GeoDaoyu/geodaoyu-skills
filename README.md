# geodaoyu-skills

[![skills.sh](https://skills.sh/b/GeoDaoyu/geodaoyu-skills)](https://skills.sh/GeoDaoyu/geodaoyu-skills)

Personal collection of agent skills — plain `SKILL.md` bundles, not tied to any single agent.

Each skill is just a directory under [`skills/`](skills) with a `SKILL.md` (YAML frontmatter: `name` + `description`, then the instructions). Any agent that understands the Agent Skills convention can load them, including **Claude Code** and **DeepSeek (DSH)**.

## Skills

### ramda

Ramda functional programming library skill. Provides guidance on function selection, common patterns, anti-patterns, and design philosophy for the Ramda library (272 auto-curried, data-last functions).

Trigger: mention of Ramda, Ramda functions (R.map, R.pipe, R.lens, etc.), point-free JavaScript, or functional programming with Ramda.

### trip-packing-list

出差行李清单 skill。以长期维护的基础清单（工作 / 生活 / 现场购买 三类）为骨架，按出差季节、天数、目的地天气和行程性质做裁剪与补充，输出可直接勾选的 Markdown 清单。

Trigger: 出差、要带什么、行李清单、打包、收拾行李、出差准备、packing list。

### weekly-report

个人周报 skill。扫描配置的 GitLab 目录，按本人身份（`--author`）过滤本周提交，结合用户补充的会议、面试等非编码工作，输出按项目分组的条目式周报——「一、项目 → 1. 工作项」，没有段落标题，末尾固定「其他」收通用事务；支持 monorepo 按子应用（scope）拆分。

Trigger: 周报、本周完成、工作总结、写周报、生成周报。

### project-report

项目报告 skill。只统计用户给定路径下的项目（不会再自己去 GitLab 目录里遍历），且包含项目内**全部成员**的提交，输出「本周进展 / 风险问题 / 下周计划」三段式的项目维度报告——只看项目推进到哪了，不写是谁做的。默认本周，支持上周、近两周、指定区间；多个仓库默认各自成段，只有用户明确说明属于同一个项目时才合并成一段，进展直接平铺、不加应用名前缀，并用文件路径复核伪 scope。

Trigger: 项目报告、项目周报、项目进展、项目汇报、项目这周做了什么、统计某项目本周的提交。

### jiangnan

江南文风写作 skill。两种用法：**给大纲 → 成文**（补齐第一画面 / 代价 / 信物，按片段、短篇、中篇三档骨架写，贯穿画面先行、缺失驱动、反差构图、信物、时间折叠、不说破六条内核）；**给现成文字 → 润色**（去锚定 → 冗余切除 → 句式注入 → 通感激活 → 软转折加固，只改质感不动骨架）。带 `references/` 句式库、通感对照表、慎用词表与两个完整范例。**只借文风，不涉及任何具体作品的角色、设定或续写。**

Trigger: 江南风格、江南文风、江南体、用江南的笔法写、模仿江南、润色成江南风格、悲壮热血、少年感文字、画面感强的小说，或"照这个大纲写成故事""把这段改得更有画面感 / 更催泪"。

### tech-writing

技术文档写作 skill，读者是技术同事和同行。从作者本人的 **66 篇**技术文字（`blog/source/_posts/` 47 篇 + `chu/docs/` 19 篇）里量出他的写法：**代码占八成、83–90% 的段落只有一句、句子中位 20–22 字、不用 `——` 和 `……`**。按六类文档（设计文档 / 约定与规范 / 决策记录 / 教程步骤 / 踩坑记录 / 备忘速记）各自的骨架成文。缺的技术事实先问（最多 3 个），问不出来的用 `<占位>` 标出，绝不编造版本号和报错文本；**出稿必须校对，不留错别字**。带 `references/` 句式库、引导句对照表、文档语域专章、六类范例与实测数据。

Trigger: 帮我写篇文档 / 写个设计文档、用我的文风写、把今天这个坑记一下、写个教程、整理成文章、说明一下这个设计、这个可以写一篇，或丢来一个技术话题 / 一段报错 / 一个刚做完的需求 / 一个模块设计。只管技术写作，不写周报、邮件、产品文案和纯文学。

### dsh-plugin-design

DSH（DeepSeek Harness）Web 插件界面设计规范。不是视觉主题：以 DSH 原生控件「完全权限」「选择模型」为样本，规定 slot 入口、28px composer chip、菜单材质、键盘与焦点、确认和反馈的交互契约。也规定 composer 工具行动作共用的入口常亮、提交后回会话、成功反馈和提示词 locale，以及带主卡片和收尾轨道的分区动作菜单。数值取自 DSH 0.4.0-rc.1 源码，覆盖原则、token、交互式样、硬规则与核对清单，并附源码组织约定（源码拆在 `src/client`，交付仍是单个 `client.js`）。

Trigger: 写、改或审查 DSH 插件界面（composer 入口、菜单、确认面板、结果条），或要「像原生 DSH 一样」时；也可以直接点名 `dsh-plugin-design`。

## Installation

Install with the `skills` CLI:

```bash
# List everything in this repo
npx skills add GeoDaoyu/geodaoyu-skills --list

# Install one skill globally
npx skills add GeoDaoyu/geodaoyu-skills --skill ramda -g -a claude-code
```

Or copy a skill directory into your agent's skills folder:

```bash
# Claude Code
cp -r skills/ramda ~/.claude/skills/

# DeepSeek (DSH)
cp -r skills/ramda ~/.dsh/skills/
```

Or just point your agent at this repo — skills can also be discovered from a project or custom skill root, so you can drop a skill directory (or symlink it) wherever your setup scans. No code, no build step, no dependencies.
