# 硬规则

每一条都是可以验收的。违反其中一条，就不算原生插件。

1. **界面色只用主题 token。** 色彩写 `var(--dsw-alias-*)`，圆角、焦点环、投影用现成 token。图标与插画之外不出现十六进制或 `rgb()` 颜色。
2. **入口注册在宿主分配的 slot 里。** 不向 `document.body` 追加常驻入口，不改别的插件的 DOM，不注册第二个应用根。只有菜单和确认面板可以 portal。
3. **工具行入口是 28px 的 chip。** 高 28px，13px / 20px，字重 500，图标 16px，gap 4px，圆角 `--dsw-radius-sm`，没有常驻底色。
4. **窄输入框只收文字。** 用 `@container (max-width: 460px)` 隐藏标签；保留图标和完整的 `aria-label`。
5. **浮层 portal 到 body。** `position: fixed`，`z-index: 1100`，12px 视口内边距，`--dsw-elevation-prominent` 和 menu surface 材质。不自己调阴影，不写另一套遮罩。
6. **拿不准就量。** 面板上下选择按实际高度与剩余空间算，夹在视口里；监听 `resize` 与 `scroll` 的捕获阶段。
7. **空闲时只从 pointerdown、Escape、取消或选中项关闭。** 点击触发器和面板内部不算外部。**不要用 `blur` / `focusout` 关闭。** 提交后的关闭按第 9 条。
8. **菜单有 menu 语义。** `role="menu"` / `menuitem` / `menuitemradio`，方向键走可用项，Enter 或 Space 激活，Escape 关闭并把焦点还给入口。Tab 等同 Enter 激活当前行，Shift+Tab 关闭；焦点在入口时 Tab 进入列表第一项。
9. **一次动作只提交一次，提交完成后回到会话。** 用 pending 锁；会调用 `session.prompt` 的发送动作再加 600ms 冷却。提交中入口和面板 `aria-busy`，入口文字与尺寸不变，用面板里的 `role="status"` 说明状态，可执行选项禁用。成功后关闭面板并把焦点还给入口；失败留在面板里，清锁清冷却后可原地重试。
10. **选择明确就直接生效。** 菜单项、时间选项、模型选项本身就是选择，例如「提交 / 拆分提交 / 推送」或选好时间「安排发送」。改权限、不可撤销或没有选项可选的立即发送才加确认；确认面板只有主操作会执行，打开它不发请求。
11. **反馈留在现场，成功反馈看动作。** 进行中用 `role="status"`，失败用 `role="alert"`。会让模型回话的发送，回复本身就是反馈，不再加结果条；没有自然回复的后台结果才用 `conversation.input.dock` 的 `role="status"` 结果条。不用全局 toast 或 `window.alert`。
12. **所有文案走 `ctx.locale`，包括固定提示词。** `zh` 和 `en` 一起改。发给模型的提示词也存进字典，用当前 `t(...)` 取；不在 `actions.js` 或发送代码里写死某一种语言。按钮用动词，短标签不加句号，句子可以结束。不出现未经翻译的硬编码字符串。
13. **会话状态属于会话。** 切换 `sessionId` 时清掉面板、错误和 pending；跨会话的数据用按 session 索引的内存表，并用 `useSyncExternalStore` 读。
14. **走应用自己的动作路径。** 发送用 `session.prompt(..., 'queue')`，任务用 `ctx.remote.schedule.create`。不模拟 composer，不写自己的投递机制。发固定指令的动作不改草稿；动作自己消费草稿时，成功后清掉这份草稿。
15. **不导入宿主的 Client 包。** 例如 `@deepseek-ai/dsh-client-ui-primitives`。照着它的 markup、CSS 和行为写一份自己的；`dsh.client.inject` 里只保留排序用的入口。
16. **所有副作用都有回收。** 注册、样式、监听器、计时器放进 `ctx.effect` 或组件 effect，并在清理函数里撤销。factory 不执行副作用。
17. **入口常亮。** 空会话、空草稿、没有可提交的东西时，入口仍在原位、原样：不消失、不变淡、不设 `aria-disabled`，也不提前提示「先输入内容」。没有内容可执行时，点击静默无操作；正在提交的锁不算这条。

## 反例速查

| 错 | 对 |
| --- | --- |
| `color: #7f7f7f` | `color: var(--dsw-alias-label-secondary)` |
| 工具行里放 32px 带边框的按钮 | 28px 无底色 chip，hover 才有底色 |
| 在 `document.body` 上挂一个 fixed 的常驻入口 | 注册到 `conversation.input.left` |
| 空会话或空草稿让入口消失、变灰 | 入口常亮；没有可执行内容时静默无操作 |
| `menu.addEventListener('blur', close)` | `document.addEventListener('pointerdown', …, true)` 加 Escape |
| 失败后弹全局 toast | 在操作旁显示 `role="alert"`，并保留一个能直接重试的位置 |
| Esc 关闭后焦点掉到 body | Esc 或取消后 `trigger.focus()` |
| 用 `rect.top > 260` 猜上下 | 比较触发点到视口上下边缘的实际空间 |
| 菜单项选中用蓝色胶囊 | 行尾 check 或 hover 底色，颜色取 token |
| 每个成功动作都加 dock 结果条 | 模型会回话的发送，回复就是反馈；只给没有自然回复的后台结果放结果条 |
| 提示词写死在 `actions.js` 里只有英文 | 提示词进 `zh` / `en` 字典，发送时用 `t()` 取 |
| 固定 `width: 280px` 的菜单 | 内容决定宽度，`max-width: calc(100vw - 24px)` |
| 切换会话后还显示上一会话的「已安排」 | 结果条按 `sessionId` 存，切换时不串 |
| `panel.addEventListener('click', close)`（面板里点也关） | 判断 `contains(target)`，只关外部点击 |
| 在 JSX 里写中文 `title="发送"` | `title={t('confirm.send')}`，同时补 `zh` 与 `en` |
| 在 `apply()` 里 `document.head.appendChild(style)` 不返回清理函数 | `ctx.effect(() => mountStyles(), '…: styles')`，返回移除函数 |
