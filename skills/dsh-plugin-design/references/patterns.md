# 交互式样

## 工具行 chip

入口就在 `conversation.input.left` 的普通流里，尺寸按[尺寸与 token](tokens.md)里的工具行 chip。文字左边放图标，glyph 16px，`aria-hidden`。按钮的可访问名字始终完整：

```jsx
<button
  type="button"
  className="your-trigger"
  aria-label={t('trigger')}
  aria-haspopup="menu"
  aria-expanded={open}
  title={t('trigger.tooltip')}
>
  <Glyph />
  <span className="your-trigger-label">{t('trigger')}</span>
</button>
```

- 点击切换面板；再点一次关闭。
- 入口有 `aria-haspopup` 和 `aria-expanded`。菜单用 `menu`，确认和选择面板用 `dialog`。
- 不要只靠 hover 显示入口，不要给它常驻的强调色底。
- 入口不因空会话、空草稿或没有可提交的东西而消失、变淡或设 `aria-disabled`。真没有内容可执行时，点击静默无操作；见[工具行动作](composer-actions.md#入口常亮)。
- 正在发送时设置 `aria-busy`，并禁用面板里的可执行选项。入口文字、宽度和位置不变；进行中的说明放在面板里，用 `role="status"`。
- 提交中面板留在原地；成功后关闭面板，把焦点还给入口、回到会话。
- 窄容器由宿主 CSS 的 `@container (max-width: 460px)` 负责收起标签；收起后图标仍有完整名字。

## 锚定菜单

菜单是一组选项，不是一张页面。视觉上照原生的 MenuSurface，尺寸与行高按 token。行为上：

- 打开时焦点在入口或首个可用选项上。用方向键可以立即在可用行之间移动，到边界回绕。
- `ArrowDown` / `ArrowUp` 在选项间移动；`Enter` 或 Space 激活当前项。焦点在入口上时，`ArrowDown` 可以直接打开并进到第一项，`ArrowUp` 进到最后一项。
- `Escape` 关闭，并把焦点还给入口；事件要 `stopPropagation()`，不交给聊天区。
- 原生 Menu 的 `Tab` 等同 Enter，激活当前聚焦的那一行；`Shift+Tab` 等同 Escape，关闭并把焦点还给入口。焦点在入口上时，`Tab` 进入列表第一项。沿用这套语义，不要让 Tab 在菜单里死循环。
- 点击菜单外任意位置（`pointerdown` 捕获阶段）关闭；点击入口只切换，不算外部点击。
- **不要用 `focusout` / `blur` 关闭菜单。** 手机 Safari 点面板里的按钮时，焦点会先跑到输入框，菜单会先消失，按钮就点不到了。
- 菜单项用 `role="menuitem"`；有选中状态的用 `menuitemradio` 加 `aria-checked`。禁用的行用 `aria-disabled="true"` 或 `disabled`；忙碌时在菜单上设置 `aria-busy`。
- 选中状态用行尾的 check，或者 hover 底色。不要用带填充色的 pill 表示当前项。
- 有描述时，把一行两级信息放在同一个 `menuitem` 内：主句 13px，下面 11px 的提示。不要把提示做成 tooltip 才看得到。

菜单用 `role="menu"` 与 `aria-label`。用 `aria-controls` 指向当前打开的菜单 id。方向键在不可用的行上要跳过。

## 确认

先问“用户是不是已经在一个明确的控件里做出了选择”。

- 菜单项、时间选项、模型选项本身就是选择。点它就直接生效，不再加一层确认。例如「提交 / 拆分提交 / 推送」，或者选好时间点「安排发送」。
- 改权限、不可撤销、涉及用户没有在选项里明确见过的外部动作：先确认。确认里加一个要勾选的认可，认可前确认按钮禁用。原生 `RiskConfirmation` 的模态宽 440px、正文 14/22、勾选框 14px、主按钮最小宽 136px，可照着做。
- 入口本身就是一个立即发送的单一动作（按钮本身说不清会发出什么）时，先确认。只要面板里已经有菜单项、时间选项这样的明确选择，选中就是决定。

低风险的确认用贴着入口的小面板，样式按 token 里“确认面板”。内容结构固定：

1. 一句问题式标题，写清会发生什么：“发送这条指令？”
2. 一句正文，写清范围与结果：“读取……并发送到当前会话。”
3. 右下角两个动作，取消在左，主操作在右。

行为：

- **打开确认永远不发请求。** 只有主操作按钮触发真正的发送。
- 打开后焦点落在取消（安全的那一个），不是主操作。
- `Escape`、点外面、点再次点入口，都只关闭，不发送。
- 主操作开始后，面板留在原地并显示状态；成功后关闭面板、回到会话，失败则留在面板里可重试。不要把确认面板在点下主操作时先关掉，再把错误挂到工具栏。
- 主操作按钮的文案说结果，用动词，如「发送」「安排发送」，不用「确定」。

```jsx
<div role="dialog" aria-label={t('confirm.title')} className="your-confirm">
  <div className="your-confirm-title">{t('confirm.title')}</div>
  <p className="your-confirm-body">{t('confirm.body')}</p>
  <div className="your-confirm-actions">
    <button ref={cancelRef} type="button" onClick={dismiss}>{t('confirm.cancel')}</button>
    <button type="button" disabled={busy} onClick={confirmSend}>{t('confirm.send')}</button>
  </div>
</div>
```

## 结果条

结果是用户刚完成的事，不是新任务。它不是每个成功动作的固定收尾：会让模型回话的发送，回复本身就是反馈，不再加结果条；后台完成、没有自然回复的结果（例如创建定时任务）才在 `conversation.input.dock` 放一条结果条：

- 一条结果只说一件事，主句 13px / 24px，说明 12px / 20px，图标在左，关闭在右。
- 用 `role="status"`，不要抢焦点的对话框。
- 约 10 秒后自己消失；关掉它只是关掉提示，不回滚已经完成的任务。
- 结果条属于当前会话。切换 session 时不能把上一会话的结果带给下一会话。
- 只报当前页面知道的事。刷新后没有结果可显示，不要生成假的成功状态。
- 宽度和位置交给 dock 自己的布局变量，不另写一个居中公式。

## 进行中与失败

- 进行中：入口和面板设 `aria-busy`；面板内用 `role="status"` 的文字说明状态。入口文字和位置不变，可执行选项禁用，避免重复提交。
- 失败：留在能重试的位置。小面板内的失败放面板正文下，用 `role="alert"`；入口旁的失败用 `role="alert"` 的短句。
- 错误要有可读的主句（如「发送失败，请重试」），原始错误信息放在 `title` 或第二行；不要把错误码当成唯一文案。
- 不要用全局 toast、`window.alert` 或成功弹窗。失败信息不要自动消失得比用户读完还快。
- 发送动作已经有 `pending` 锁时，再加 600ms 冷却；处理函数返回失败后要把锁和冷却都清掉。

## 会话与草稿

- 读草稿用 slot 的 `useInput`，用最小切片：`draft`、`attachmentIds.length`。读会话用 `useSession` / `useSessions` / `useProjection`，不要另造一份会话订阅。
- 发送用 `ctx.sessions.binding(sessionId).session.prompt([{ type: 'text', text }], 'queue')`，不碰草稿、引用和附件。插件自己改写了草稿时，才用 `inputActions.setDraft`。
- 依赖 session 的 UI 状态在 `sessionId` 改变时清掉：面板、错误、pending、焦点。
- 有全局的等价物时不要把它搬到模块变量。确实要按 session 存的内存结果（如结果条）用 `Map<sessionId, report>` 并配 `useSyncExternalStore`，切换会话要能拿到正确的值。

## 定位与层叠

- 面板 portal 到 `document.body`。输入框里的祖先会裁剪 fixed 内容，不能直接放在 slot 返回的树上。
- `position: fixed`，`z-index: 1100`。不要超过宿主菜单的层级，不要新增一层 overlay 体系。
- 先量触发元素的矩形和面板高度，再决定在上方或下方。上方优先；上方放不下且下方放得下时放下方；两边都不够时选空间大的一边，并把面板夹在 12px 视口边距里。不要用 `rect.top > 260` 这类硬阈值。
- 监听 `resize` 与捕获阶段的 `scroll` 重新定位；关闭时把监听器和观察器都清掉。
- 菜单与确认面板是同一个材质，但尺寸不同；不要为了“一致”把确认面板压扁成菜单的宽度。
