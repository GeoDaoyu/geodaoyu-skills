# 原生参照

以 DSH 0.4.0-rc.1 输入框工具行里的「完全权限」和「选择模型」为准。它们不是要模仿的视觉风格，而是插件已经能直接对照的行为样本。

两个控件都从同一枚 28px 的工具行 chip 开始，都调用宿主同一个 Menu 材质，都在关掉后把焦点还回入口。

## 完全权限

文件：`@deepseek-ai/dsh-client-ui-permission-presets/src/client/PermissionSelect.tsx` 与 `PermissionSelect.module.css`。

**入口**

- 无底色 chip，28px 高，`border-radius: var(--dsw-radius-sm)`，13px / 20px / 500，`--dsw-alias-label-secondary`。
- 权限图标 16px Medium（固定 1.3px 描边）+ 当前权限名 + caption 色 chevron。左侧 padding 12px，右侧 4px。
- `aria-label` 是「权限：完全权限」这种完整名字；`title` 是当前权限的说明。
- 窄输入框收起的是文字，不是图标：有图标才隐藏标签，没有图标的宿主权限名仍保留文字。

**菜单**

- 点开菜单，列出全部权限。选中项有 check。菜单项用 14px Regular 图标（1px 描边），行高与文字按原生菜单。
- 焦点在菜单项上时与 hover 同色，不加浏览器默认 outline。
- 目录刷新、当前值消失或失联时，关闭未提交的菜单与确认，不保留过期的选中意图。

**代价高的选择**

- 选「完全权限」或实验性的「自动审查」时不直接生效，先弹 `RiskConfirmation`：模态宽 440px，勾选「我知道了」之前主按钮禁用；`Escape` 或取消关闭，不改变当前值。
- 普通的「仅可查看」「工作区内修改」直接提交，不拦。
- 提交期间触发按钮显示待定值并禁用，不乐观地把当前值改掉。

## 选择模型

文件：`@deepseek-ai/dsh-client-ui-model-selection/src/client/ModelSelect.tsx` 与 `ModelSelect.module.css`。

**入口**

- 同一枚 28px chip，13/20 / 400，`padding: 0 4px 0 8px`，模型图标 16px。
- 模型名后面可以带推理强度；空间不够时先省略强度，再省略模型名，chevron 始终在。
- 一行放不下时，宿主自己的行布局把文字换成 Models 图标；完整模型与强度仍在 `aria-label` 和 tooltip 里。这说明：窄屏收起文字不是把信息删掉。

**菜单**

- 上方优先，右边缘对齐，与触发点相距 8px，视口内边距 12px。宽 240–420px，高不超过 `min(360px, 100dvh - 96px)`，padding 4px。
- 模型按 provider 分组；组标题是吸顶的。当前项在行尾打 check。
- 目录超过 4 个模型时显示搜索。手机和触屏上搜索框不自动聚焦，直到用户点它或开始键盘操作；coarse pointer 下搜索框字号 16px，防 Safari 缩放。
- 选择在提交中：trigger 的 chevron 换成 spinner，相关行同样显示 spinner。被拒绝时菜单保持打开并显示错误。
- 成功之后焦点回到 trigger，但不画焦点环；`Escape` 或 `Shift+Tab` 先退一层，再关闭。`Tab` 回到搜索框。
- 重开时清掉上次的搜索，选中态始终由同一份目录数据给出。

**为什么它算原生**

1. 用户不用学新的入口形状：同一排、同一高、同一种 hover。
2. 用户不用学新的菜单行为：点外关闭、Esc 返回、方向键移动、选中打勾。
3. 用户不会在看不见状态的地方猜：待定在 trigger 上，失败在菜单里。
4. 危险动作有独立的一道确认，并且只有在用户勾选认可之后才能确认。

## 提炼

| 原生做法的观察 | 落成的规则 |
| --- | --- |
| 28px 的无底色 chip，13/20，16px 图标 | 工具行 chip |
| hover 底色、禁用变淡、2px 焦点环 | chip 状态 |
| `role="menu"`、选中 check、hover 即焦点色 | 菜单 |
| 上下文在 body portal，12px 视口边距，上方优先 | 定位与层叠 |
| 只有「完全权限」这类代价高的选项才弹确认 | 动作的代价决定确认 |
| 待定与失败显示在入口或菜单里 | 进行中与失败 |
| 窄屏先省字，名字留在 aria-label | 标签收起 |
| 触屏不自动聚焦搜索框，输入框 16px | 键盘与触摸 |

这份原生参照只定义菜单的行为与材质。「主卡片 + 收尾轨道」是[交互式样](patterns.md#分区动作菜单)里定义的共享 composer 构图，不来自宿主 Menu 的原生行；它仍复用上面的 menu 语义、焦点、关闭与反馈契约。
