# 核对清单

先跑机器能判断的，再看浏览器里才能看见的。

## 机器检查

- [ ] `npm run build` 重新生成了 `client.js`，构建后没有多余的文件改动。
- [ ] `npm test` 通过（纯函数：时间、定位）。
- [ ] `node --check index.js` 和 `node --check client.js` 通过。
- [ ] `package.json` 的 `files` 包含构建产物，`exports["./client"]` 指向它。
- [ ] `ctx.effect` 的每一个注册都返回清理函数；factory 没有副作用。

## 入口

- [ ] 注册的是正确的 slot，id 和 order 没有占用宿主已有的项。
- [ ] 入口高 28px，13px / 20px，图标 16px，gap 4px，圆角 `--dsw-radius-sm`。
- [ ] 没有常驻底色；hover、focus-visible、disabled 三种状态都用 token。
- [ ] 窄到 460px 以下时标签收起，图标可辨认，`aria-label` 仍是完整名字。
- [ ] 入口在空会话、已有会话里的显示规则与 README 一致。
- [ ] 不需要入口时真的不显示，不用 `opacity: 0` 占位。

## 浮层

- [ ] portal 到 `document.body`，`position: fixed`，`z-index: 1100`。
- [ ] 使用 `--dsw-elevation-prominent`、`--dsw-menu-surface-fill`、`--dsw-menu-backdrop-filter`，没有手写阴影。
- [ ] 触摸设备有 `--dsw-alias-bg-base` 的 backing，文字不会从面板后面透出来。
- [ ] 上下定位按实际尺寸；左右夹在 12px 视口边距内。
- [ ] 滚动和窗口变化时会重定位，关闭后监听器被移除。
- [ ] 窄屏没有横向滚动条，长文案会换行或省略，不撑破布局。

## 键盘与触摸

- [ ] Tab 能到入口，Enter 或 Space 能打开。
- [ ] 菜单里 `ArrowUp` / `ArrowDown` 可以走可用项，`Enter` / Space 激活，Escape 关闭并归还焦点。
- [ ] 菜单行上 Tab 等同 Enter，Shift+Tab 关闭并归还焦点；焦点在入口时 Tab 进入第一项。不会困在菜单里。
- [ ] 外部 `pointerdown` 会关闭，点面板内部不会；再次点入口是切换。
- [ ] 没有 `blur` / `focusout` 关闭。
- [ ] 手机 Safari 上点选项，第一次点击就生效，而且只生效一次。
- [ ] coarse pointer 的输入控件字号 16px，不会触发页面缩放。

## 状态与反馈

- [ ] 进行中有 `aria-busy`（和可见状态文字），主操作禁用。
- [ ] 连点只会发出一条消息或只创建一个任务。
- [ ] 失败后锁被释放，用户有一个能直接重试的位置，错误是 `role="alert"`。
- [ ] 只有确认的主操作会真正执行；打开、取消、点外面或 Escape 都不发请求、不创建任务。成功结果在 dock 的 `role="status"` 结果条里。
- [ ] 结果条按 session 隔离，约 10 秒后自动消失，关闭不会撤销已创建的任务。
- [ ] 切换会话会清空本地的面板、错误与 pending 状态。
- [ ] 发送不会改草稿、引用或附件；新会话首页的目标是新建会话。

## 用语与可访问性

- [ ] 每一个可见字符串和 `aria-label` 都通过 `t(...)`，zh 和 en 都有。
- [ ] 按钮是动词，短标签没有句号；术语跟 DSH 一致。
- [ ] 菜单、对话框、状态、错误都有正确的 role 与 label。
- [ ] 暗色与亮色主题都读过一遍，没有硬编码颜色。
- [ ] 开启了「减少动态效果」时没有动画。
- [ ] 页面控制台没有 `slot entry crashed`；卸载插件后入口、样式和监听器都消失。

## 最后一步

用 subagent 或自己从用户视角走一遍主流程，检查入口是否好找、点下去是否知道发生了什么、失败时是否知道下一步。把看不到的项目写成「未验证」，不要写成通过。
