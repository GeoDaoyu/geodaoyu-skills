# 源码组织

DSH 的 Web 插件通过 `dsh.client` 声明的 `./client` 导出一个浏览器入口。加载器只取这一个文件，没有自动发现同级 JS 或 CSS 的机制。所以源码可以拆，交付仍是 `client.js`。

插件 UI 是注册进 slot 的 React 组件，不是独立的 HTML 文档。不要为它加 `index.html` 或 iframe：那会拿不到宿主的主题、locale 与布局。

## 目录

```text
<plugin>/
├── index.js                  Host 半边
├── client.js                 构建产物，不手改
├── src/client/
│   ├── index.jsx             入口：inject、apply、slot 注册
│   ├── components/           React 组件
│   ├── styles/               按区域拆的 CSS
│   ├── messages.js           zh / en 字典
│   ├── constants.js          尺寸、冷却、时间常量
│   └── lib/                  纯函数（定位、错误文案）
├── scripts/build.mjs         esbuild 打包脚本
├── test/*.test.js            node:test 测试
├── locale/{zh,en}.json       插件管理器标题与说明
└── cordis.patch.yml
```

## 构建

```bash
npm run build     # src/client/index.jsx -> client.js
npm run watch     # 监听源码改动
npm test
npm run check     # node --check index.js 与 client.js
```

`client.js` 由 `scripts/build.mjs` 生成。它在 esbuild 的 banner 里注册 `window.__ModuleLoader__.load({ id, factory(require) { … } })`，把 CJS bundle 包成 DSH 认识的 factory。

React 不进 bundle。`react`、`react-dom`、`react/jsx-runtime` 都设为 external，由宿主的模块表提供。JSX 用 automatic runtime；`react/jsx-runtime` 从 DSH 0.3.0-rc.2 起就由 `dsh-client-ui-react` 提供。

CSS 按 esbuild 的 text loader 读成字符串，`index.jsx` 把它拼进一个 `<style>`，通过 `ctx.effect` 挂载和回收。`/plugins` 路由不会为插件提供任意 CSS 文件，所以不要把样式当独立 stylesheet 引用。

CSS 类名统一带插件前缀（`ddc-`、`dgc-`、`dss-`），避免进入宿主页面后互相覆盖。状态、面板、计算函数按功能拆开，不为每个函数建一个文件。纯函数（定位、时间）放 `lib` 或直接放 `src/client`，配 `node:test` 的测试。

## 改动时

1. 改 `src/client`，不直接改 `client.js`。
2. 重跑 `npm run build`，把更新后的 `client.js` 一起提交。
3. 跑 `npm test`、`npm run check`，再到 DSH Web 里刷新验证。
4. 行为变化时同步两份 README、AGENTS 与插件文案。
