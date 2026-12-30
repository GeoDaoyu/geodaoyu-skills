# 尺寸与 token

数值取自 DSH 0.4.0-rc.1 的源码。插件里的每一个尺寸、颜色、圆角都应该是某个 token 的引用，或者这里写明的原生/共享模式数值。原生控件改版时以新源码为准。

## 工具行 chip

| 项 | 值 | 原生出处 |
| --- | --- | --- |
| 高度 | 28px | `PermissionSelect` / `ModelSelect` 的 `.trigger` |
| 字号 / 行高 | 13px / 20px | 同上 |
| 字重 | 500（权限）/ 400（模型） | 同上；插件动作入口沿用 500 |
| 图标 | 16 × 16 | 权限图标 Medium，模型图标 16 |
| 图标与文字间距 | 4px | 同上 |
| 左右内边距 | 无 chevron 时 0 8px；带 chevron 时 0 4px 0 8–12px | 原生两枚 chip |
| 圆角 | `var(--dsw-radius-sm)`，8px | `base.css` |
| 文字色 | `var(--dsw-alias-label-secondary)` | 原生 `.trigger` |
| hover 底色 | `var(--dsw-alias-interactive-bg-hover)` | 原生 `.trigger:hover` |
| 禁用文字色 | `var(--dsw-alias-label-dimmed)` | 原生 `.trigger:disabled` |
| 键盘焦点 | `box-shadow: 0 0 0 2px var(--dsw-focus-ring-color, var(--dsw-alias-state-business-primary))` | 原生 `.trigger:focus-visible` |
| 标签收起 | `@container (max-width: 460px)` | `InputBar .row` 是 size container，`PermissionSelect` 在 460px 收起标签 |

460px 是宿主的值，照抄。标签收起后保留 `aria-label` 和 16px 图标；只有图标本身能区分状态时才可以留一个无名的图标入口，否则把名字放回 `aria-label`。

## 浮层与菜单

| 项 | 值 | 原生出处 |
| --- | --- | --- |
| 定位 | `position: fixed`，portal 到 `document.body`，`z-index: 1100` | `Menu.module.css` 的 `.portal` |
| 视口内边距 | 12px | 同上 |
| 与锚点的间隙 | 4px（原生菜单）/ 6px（三个插件的 composer 面板） | `Menu` 用 4px，现有插件面板用 6px |
| 圆角 | `var(--dsw-radius-lg)`，16px | `MenuSurface` / 插件面板 |
| 投影 | `box-shadow: var(--dsw-elevation-prominent)` | 原生菜单 |
| 描边 | 用 `--dsw-elevation-stroke-color`，由 elevation 的投影自带 0.5px 描边；原生菜单重绑为 `var(--dsw-alias-border-l1)`，插件这一组 composer 面板统一重绑为 `var(--dsw-alias-border-l4)` | 原生 `Menu` 的重绑，以及三个插件的面板 |
| 菜单内边距 | 4px（单行菜单）；6px（带提示行的插件菜单） | `Menu.module.css` 的 `.list`，以及 DingTalk / git 菜单 |
| 单行菜单项 | 最小 34px，padding 6px 8px，圆角 `var(--dsw-radius-md)`，gap 6px | `Menu.module.css` 的 `.item` |
| 带提示的菜单项 | 主标签 13/20，下方提示 11/16；padding 7px 8px，gap 1px | DingTalk / git 的动作菜单 |
| 菜单行文字 / 提示 | 13px / 20px；提示 11px / 16px，`--dsw-alias-label-tertiary` | 同上 |
| 禁用行 | `opacity: 0.4`，`cursor: not-allowed` | 同上 |
| 菜单行 hover / 键盘焦点 | `var(--dsw-alias-interactive-bg-hover)`，不叠浏览器默认 outline | 同上 |
| 菜单分组标题 | 11px / 15px，`--dsw-alias-label-tertiary` | 同上 |
| 菜单分隔线 | `0.5px solid var(--dsw-alias-border-l2)` | 同上 |
| 确认面板宽度 | 280px，`max-width: calc(100vw - 24px)` | 确认面板式样 |
| 确认面板内边距 | 12px | 同上 |
| 确认面板标题 / 正文 | 标题 13px / 20px / 600；正文 12px / 18px / `--dsw-alias-label-secondary` | 同上 |
| 确认面板按钮 | 28px 高，padding 0 12px，圆角 `var(--dsw-radius-sm)`，12px 字 | 同上 |
| 主按钮 | 底色 `var(--dsw-alias-button-primary-fill)`，文字 `var(--dsw-alias-label-primary-foreground)`，hover `var(--dsw-alias-button-primary-hover)` | 同上 |
| 面板最大高度 | 不超过 `100dvh - 96px`，超出时让内容滚动 | `ModelSelect` 的 `.menu` |

默认菜单和模型选择的宽度由内容决定。原生菜单的宽度范围是 144–360px，模型菜单是 240–420px；分区动作菜单固定 420px（见下），插件确认面板固定 280px。不要为了「统一」把所有面板定成同一个宽度。

## 分区动作菜单

当动作菜单有一个明确的主路径和若干收尾动作时，使用这套共享 composer 构图。它仍是宿主 menu surface 上的菜单，不是新的浮层体系。交互契约见[交互式样](patterns.md#分区动作菜单)。

| 项 | 值 | 出处 |
| --- | --- | --- |
| 面板宽度 | 420px；`max-width: calc(100vw - 24px)`；视口 ≤460px 时上下堆叠 | 共享 composer 模式（dsh-dingtalk-context 1.1.0） |
| 面板内边距 / 两区间距 | 6px / 6px | 同上 |
| 主卡片 | 左侧 `flex: 1`；min-height 136px；padding 13px 10px 11px 12px；gap 8px；圆角 `var(--dsw-radius-md)`；背景 `--dsw-alias-state-business-primary`；文字 `--dsw-alias-label-primary-foreground` | 同上 |
| 主卡片标签 / hint | 13px / 20px / 600；hint 11px / 16px，前景色 84% 混合 | 同上 |
| 主卡片 meta 徽标 | 11px / 16px；padding 5px 8px；圆角 `var(--dsw-radius-xl)`；前景色 15% 浅底 | 同上 |
| 主卡片图标 / 箭头 | 16px / 22px 容器（12px 箭头）；箭头容器圆角 `var(--dsw-radius-xl)`、前景色 15% 浅底 | 同上 |
| 主卡片 hover / focus | hover 叠 `--dsw-alias-interactive-bg-hover-accent`；键盘焦点用 `--dsw-focus-ring-width` 的 inset 环，颜色 `--dsw-alias-label-primary-foreground`，可同时叠 hover | 同上 |
| 收尾轨道 | 右侧 150px 宽；padding-left 6px；左边线 0.5px `--dsw-alias-border-l2`；无标题 | 同上 |
| 收尾行 | min-height 40px（≤460px 时 36px）；padding 0 6px；gap 6px；圆角 `var(--dsw-radius-sm)`；标签 12px / 18px / 500；图标 14px | 同上 |
| 收尾行颜色 / 状态 | 标签 `--dsw-alias-label-secondary`；hover/focus 底色 `--dsw-alias-interactive-bg-hover`、文字 `--dsw-alias-label-primary`；各行完全同级 | 同上 |
| 窄屏（`@media (max-width: 460px)`） | 上下堆叠；主卡片 min-height 104px；轨道宽 100%、padding-top 6px、border-top 0.5px；收尾行 min-height 36px | 同上 |
| 禁用项 | opacity 0.4，cursor not-allowed | 原生菜单，分区动作菜单沿用 |

从动作菜单进入的不可撤销确认使用 280px 面板时，正文仍是 12px / 18px，但主按钮最小宽 136px（与原生 `RiskConfirmation` 一致）；打开后焦点在取消，勾选认可前主按钮禁用。权限变更或范围说不清的确认仍按原生 `RiskConfirmation` 的 440px 模态处理。

## 表面材质

原生浮层不是一块纯色卡片。它有三层：

```
.dgc-panel           // 容器，不透明背景
  .dgc-material      // z-index: -1，--dsw-menu-surface-fill + --dsw-menu-backdrop-filter
  .dgc-backing       // z-index: -2，--dsw-alias-bg-base，仅触摸设备显示
```

`--dsw-menu-surface-fill` 与 `--dsw-menu-backdrop-filter` 是半透明与模糊的来源。`--dsw-alias-bg-base` 的 backing 在 `@media (hover: none), (pointer: coarse)` 下显示，防止触摸设备上聊天文字从菜单后面透出来。

macOS 原生菜单另外用 CSS anchor 定位整个 backing。插件用 body portal + 固定定位时，按上面的触摸设备做法处理就够。不要把 `backdrop-filter` 放到会创建新的 fixed containing block 的祖先上，也不要给容器加 `opacity`。

有一个已确认的例外。schedule 的时间面板在 iOS 上用 `backdrop-filter` 时会吞掉投影里的 0.5px 描边，所以它把 `--dsw-elevation-stroke-color` 设为 `transparent`，再画一条 `border: 0.5px solid var(--dsw-alias-border-l4)`，只保留 elevation 的阴影层。别的浮层没有遇到这个问题时，用 `--dsw-elevation-stroke-color`，不要再加一条 `border`。

## 字体

字体继承宿主，不设 `font-family`。正文字号用 13px / 20px 或 12px / 18px，说明文字 11px / 16px。字重 400、500、600，不用更重的。时间与数字用 `font-variant-numeric: tabular-nums`。

输入控件在 coarse pointer 下字号 16px，避免 Safari 聚焦时缩放页面。模型菜单的搜索框就是先例。

## 颜色 token

界面色只从别名 token 取，暗色主题会随之切换。

| 用途 | token |
| --- | --- |
| 主文字 / 次文字 / 三级文字 | `--dsw-alias-label-primary` / `--dsw-alias-label-secondary` / `--dsw-alias-label-tertiary` |
| 更弱的文字与 chevron | `--dsw-alias-label-caption` |
| 禁用文字 | `--dsw-alias-label-dimmed` |
| hover 底色 | `--dsw-alias-interactive-bg-hover` |
| hover 强调 / 危险 | `--dsw-alias-interactive-bg-hover-accent` / `--dsw-alias-interactive-bg-hover-danger` |
| 错误 / 警告 / 成功 | `--dsw-alias-state-error-primary` / `--dsw-alias-state-warn-label` / `--dsw-alias-state-success-primary` |
| 品牌强调（焦点环缺省） | `--dsw-alias-state-business-primary` |
| 品牌浅底 | `--dsw-alias-state-business-tertiary` |
| 边框 | `--dsw-alias-border-l1` 到 `--dsw-alias-border-l4` |
| 浮层底色 | `--dsw-alias-bg-base`、`--dsw-alias-bg-overlay` |
| 主按钮 | `--dsw-alias-button-primary-fill` / `--dsw-alias-button-primary-hover` / `--dsw-alias-label-primary-foreground` |

只有图标与插画可以用固定颜色。当前主题没有对应 token 时，先考虑去掉这块颜色，再考虑新画一个 token 都不存在的色块。

## 焦点与动效

- 焦点宽度是 `--dsw-focus-ring-width`（2px），颜色走 `--dsw-focus-ring-color` 并回退到 `--dsw-alias-state-business-primary`。
- 菜单行获得键盘焦点时与 hover 用同一块底色，不另画 outline。普通按钮与 chip 用上面的 2px 焦点环。
- 动效沿用宿主的 `--ds-transition-duration`（0.2s）、`--ds-transition-duration-fast`（0.1s）与 `--ds-ease-in-out`（`cubic-bezier(0.4, 0, 0.2, 1)`）。菜单只做透明度进出，不缩放；`prefers-reduced-motion: reduce` 时取消动画。
- chevron 展开旋转 120ms ease；不要给菜单本身做弹跳。

## 出处

- `@deepseek-ai/dsh-client-ui-permission-presets/src/client/PermissionSelect.module.css`
- `@deepseek-ai/dsh-client-ui-model-selection/src/client/ModelSelect.module.css`
- `@deepseek-ai/dsh-client-ui-primitives/src/client/Menu.module.css`
- `@deepseek-ai/dsh-client-ui-primitives/src/client/MenuSurface.module.css`
- `@deepseek-ai/dsh-client-ui-conversation/src/client/skeleton/InputBar.module.css`
- `@deepseek-ai/dsh-client-ui-theme/src/styles/base.css`
- `@deepseek-ai/dsh-client-ui-theme/src/styles/focus.css`
- `@deepseek-ai/dsh-client-ui-theme/src/styles/gradient-shadow-text.css`
- 分区动作菜单（共享 composer 模式）：`dsh-dingtalk-context` 1.1.0 的 `src/client/styles/menu.css`
