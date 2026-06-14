# 现有示例逐一说明

> 配套 [SPA 接入实战指南](./INTEGRATION.zh-CN.md) 的"示例对照"册。目标是：在你照着某个 demo 接入前，先知道**这个 demo 演示的是什么、对应哪类场景、以及照它接最容易接错的点**。
>
> 仓库里的示例分三类：
> 1. **静态预构建 demo**（`demos/` 下的 `.html`）：直接用浏览器看的成品页。
> 2. **源码型 demo**（React CRA / Angular2 CLI）：需要 `npm install` 后跑起来。
> 3. **扩展自带的测试 fixture**（各扩展 `test/*.html`）：可当"最小可运行片段"参考，运行方式见 [测试文档](./TESTING.zh-CN.md)。

---

## 一、怎么打开 / 跑这些示例

### 静态站点（绝大多数 demo）
`demos/` 下的 HTML 都用**相对路径**引用 at.js、angular、扩展 bundle，并依赖 `ng-app`，因此**需要用静态服务器**打开，不要直接 `file://`（相对路径与脚本执行会失败）。`demos/index.html` 是总目录页。在线版见根 [README](./README.md) 里的 Demos 链接。

### React 组件 demo（源码型）
```bash
cd demos/examples/react-component
npm install
npm start        # 开发服务器（CRA，默认 :3000）
npm run build    # 产物在 build/（demos/index.html 链接的就是 build/index.html）
npm test         # react-scripts test --env=jsdom
```
> 注意：该 demo 依赖**已发布的 npm 包** `@adobe/target-react-component`，**不是**本仓库的 `react/component/src`。后者是扩展**源码**，前者是它发布后的产物。

### Angular2 指令 demo（源码型）
```bash
cd demos/examples/angular2/directive
npm install
npm start        # = ng serve（angular-cli，默认 :4200）
npm run build    # 产物在 dist/
npm test         # = ng test（karma + jasmine + Chrome）
```
> 同样依赖已发布的 `@adobe/target-ng-module`，对应源码在 `angular2/module/src`。

### ⚠️ 看到"默认内容"是正常的
这些 demo 需要**真实 at.js + 配置好的 Target 账号 / mbox** 才会显示真实 offer。没有真实环境时，容器会显示其中的"默认内容"（如 *"Unfortunately, we have no offer for the moment."*）——这恰好也演示了 [失败回退](./INTEGRATION.zh-CN.md#8-失败回退一览)。

---

## 二、示例总览（对照场景）

| 示例 | 路径 | 框架 / 路由 | 用到的扩展 / API | 对应场景 | 一句话看点 |
| --- | --- | --- | --- | --- | --- |
| global mbox / mboxCreate / mboxDefine·Update | `demos/examples/classic/*.html` | 无（mbox.js） | 旧版 mbox.js | —（遗留） | **老写法，别照抄** |
| Angular Route Change | `demos/examples/angular/route_change_demo.html` | ngRoute | 路由骨架 | 路由页面 | 基础 ngRoute 骨架 |
| Angular Route Change（at.js 在底部） | `…/route_change_demo_at_bottom.html` | ngRoute | 同上 | 路由页面 | at.js 放页面底部加载 |
| Angular State Change | `…/state_change_demo.html` | UI-Router | `initStates` 范式 | 路由页面 | ui-router 版骨架 |
| Angular Directive | `…/directive_example.html` | ngRoute | `initDirective` | 路由 + 指令 | 选择器自动注入 `mbox` |
| Angular2 Directive | `demos/examples/angular2/directive/` | Angular 2+ | `[mbox]` | 组件 | `[mbox]="opts"` |
| React Component | `demos/examples/react-component/` | React + react-router | `<Target>` | 组件 | `<Target data-mbox>` |
| Hash Change Event | `…/angular/hash_change_event.html` | 原生 hashchange | 手写 `getOffer` | 路由页面（手写） | **不依赖扩展的最小手写接法** |
| TrackEvent | `…/angular/track_event_example.html` | — | `trackEvent` | 事件跟踪 | 点击/事件上报示例 |
| ApplyOffer | `…/angular/apply_offer.html` | — | `applyOffer` | 通用 | applyOffer 的各种 offer 形态 |
| DTM + ngRoute + Directive | `…/angular-dtm-ngroute-directive/` | ngRoute | DTM 注入 + 指令 | 路由页面 | 标签管理器驱动、业务零侵入 |
| Route Change Delay / Promise Resolve | `…/angular/route_change_delay_promise_resolve_demo/` | ngRoute | route `resolve` 范式 | 路由页面 ★ | **防 race 的标杆范式** |
| 远程 offer 文件样例 | `remote-offers/test/promo1.html`、`promo2.html` | — | `getRemoteOffers` 的 `url` | 普通页面 | 远程 HTML 片段长什么样 |

---

## 三、逐个说明（含"接错点"）

### 1. classic mbox 系列（遗留）
`global_mbox.html` / `mbox_create.html` / `mbox_define_update.html` 演示的是**老版 mbox.js** 的写法，**不是 at.js 扩展**。仅供历史对照。**新的 SPA 接入不要照这个写**，用 at.js + 本仓库扩展。

### 2. Angular Route Change（`route_change_demo.html` / `route_change_demo_at_bottom.html`）
脚本 `js/route-change-demo-app.js`：纯 ngRoute 的 `view1`/`view2` 骨架。`_at_bottom` 版演示把 at.js 放在页面**底部**加载的情形。
- **看点**：最小 ngRoute 骨架。真正把 Target 抓取接进路由的范式见下面第 11 项。
- **接错点**：这个骨架本身**没有**把抓取绑定到路由 `resolve`。如果你在它基础上往控制器里塞 `getOffer`，要警惕 [INTEGRATION §4d 的 race](./INTEGRATION.zh-CN.md#4d-反例手写-getremoteoffers-在每次路由变更里调用)。

### 3. Angular State Change（`state_change_demo.html`）
脚本 `js/state-change-demo-app.js`：UI-Router 的 `view1`/`view2` 状态骨架，对应 [`initStates` 范式](./INTEGRATION.zh-CN.md#4b-angularjs1x-ui-router--initstates推荐)。

### 4. Angular Directive（`directive_example.html`）
脚本 `js/directive-example.js`：首行 `adobe.target.ext.angular.initDirective(sampleApp)`，并加载预构建 bundle `at-angular-directive-0.1.4+common.min.js`。演示用**选择器自动注入** `mbox` 指令。
- **接错点**：在使用 partial 视图的应用里，选择器要匹配的 DOM 在 `$viewContentLoaded` 时**可能尚未渲染**，导致指令注不进去（既不闪、也不出内容）。详见 [INTEGRATION §4c](./INTEGRATION.zh-CN.md#4c-angularjs1x-mbox-指令自动注入--initdirective)；这种情况优先改用路由 `resolve` 范式。

### 5. Angular2 Directive（`demos/examples/angular2/directive/`）
`app.component.ts` 里 `atOpts = { mbox: 'simpleDirective' }`，模板 `app.component.html` 用 `<div class="row" [mbox]="atOpts"><h4>Unfortunately, we have no offer…</h4></div>`，`<h4>` 内是默认内容兜底。
- **接错点**：demo 的**说明文案**里把示例变量名写成了 `targetOpts`，而实际 `.ts` 里叫 `atOpts`——抄的时候以你自己组件里的变量名为准。真正关键的是：**只有绑定对象的"引用"变化才会重新抓取**；就地 mutate 同一对象不会触发，每次变更检测 `new` 一个对象则会反复触发（详见 [INTEGRATION §5b](./INTEGRATION.zh-CN.md#5b-angular-2-mbox)）。

### 6. React Component（`demos/examples/react-component/`） ★接错点最重要
`index.js` 用 react-router 的 `hashHistory`；`App.js` 里有一个**全程常驻**的 `<Target data-mbox="simpleDirective">`；`View1.js` / `View2.js` 只是带静态 `.offer` 的路由视图；`Header.js` 提供 `/view1`、`/view2` 的链接。
- **★ 最容易接错的点**：demo 的 `<Target>` 挂在 `App`（布局层），**不随 `/view1`↔`/view2` 路由重新挂载**。也就是说，**这个 demo 演示不到"组件随路由反复挂载"的竞态**。如果你把 `<Target>` 放进 `View1`/`View2` 这类会被反复挂载/卸载的路由视图里，就会遇到重挂 race —— 处理办法见 [INTEGRATION §5a / §5c](./INTEGRATION.zh-CN.md#5a-react-target)。
- **另注**：demo 依赖已发布 npm 包，不是 `react/component/src`。

### 7. Hash Change Event（`hash_change_event.html` + `js/offers.js`）
手写实现（不依赖任何扩展）：`window.onhashchange` → `adobe.target.getOffer({ mbox: viewId })` → 成功后 `setContent` 把 `offer.content` 写进 `.offer`，并**先加 `mboxDefault`（隐藏）、写入后移除（显示）**。
- **看点**：最小**手写**接法，且完整演示了 flicker-free 的"先隐藏后显示"。
- **接错点**：每次 hashchange 都重新 `getOffer`，**既不去重也不取消**。如果用户快速切换导致请求重叠，**晚到的 `success` 会写进当前的 `.offer`** → 潜在的"旧顶新"。这是 [INTEGRATION §2 race 本质](./INTEGRATION.zh-CN.md#2-心智模型四个阶段) 的活样本：手写路由抓取若不绑定生命周期 / 不自校验，就会踩这个坑。

### 8. TrackEvent（`track_event_example.html`）
演示 at.js 的 `trackEvent`（点击 / 事件上报）。本指南聚焦"内容交付"，事件跟踪不在重点范围内；需要时直接读该页源码与 at.js 文档。

### 9. ApplyOffer（`apply_offer.html`）
演示直接调用 `adobe.target.applyOffer()` 的几种 offer 形态：
- `html` 类型：`applyOffer({ selector, offer: [{ type: 'html', content: '<h5>…' }] })`
- `redirect` 类型：`applyOffer({ selector, offer: [{ type: 'redirect', content: 'http://…' }] })`
- global mbox：`getOffer({ mbox: 'target-global-mbox', success: offer => applyOffer({ offer }) })`，并故意用 `setTimeout(…, 3000)` 模拟 3 秒延迟。
- **看点**：理解 `applyOffer` 的 `offer` 数组结构（`type` / `content` / `selector`）。
- **接错点**：那段 3 秒延迟正好展示了"**延迟期间若发生导航就会 race**"的时间窗——这是为什么路由场景要把抓取绑定到生命周期。

### 10. DTM + ngRoute + Directive（`angular-dtm-ngroute-directive/`）
`js/main.js` 是一个完整的 ngRoute 教程站（home / about / pricing / services / contact / blog；`/faq` 被注释掉了），但**主代码里没有任何内联 Target 调用**——Target 的注入交给 Adobe DTM / Launch 标签管理器 + 指令完成。
- **看点**：标签管理器驱动、业务代码零侵入的接法。与第 11 项（内联式）正好是两种风格。

### 11. Route Change Delay / Promise Resolve（`route_change_delay_promise_resolve_demo/`） ★范式标杆
`js/main.js` 用注释清楚标了 4 步（[INTEGRATION §4a](./INTEGRATION.zh-CN.md#4a-angularjs1x-ngroute--initroutes推荐天然防-race) 引用的就是它）：
1. 用 `$q` 把 `adobe.target.getOffer` 封装成 `adobeTargetOfferService` 的 promise；
2. 给每个路由加 `resolve: { offerData: () => adobeTargetOfferService.getOffer() }`；
3. 把 `offerData` 注入控制器；
4. `$routeChangeSuccess` 时应用 `offerData[0].content`。

`/blog`、`/blog/post` **故意不加** resolve——演示"部分路由不参与个性化"。
- **看点**：理解"**为什么 route resolve 能防 race**"的最佳示例——抓取与当前导航绑定，切走时旧 resolve 不会被应用到新视图。
- **接错点**：demo 为了简化，把内容直接 `append` 到 `document.body`；实际项目应 `apply` 到**具体容器**，否则多次导航会不断往 body 堆内容。

### 12. 扩展自带 fixture 也能当最小示例
- `remote-offers/test/promo1.html`、`promo2.html`：**远程 offer HTML 文件**的样例——`getRemoteOffers` 的 `url` 指向的就是这种同域 HTML 片段。
- `demos/examples/test/`：`at.js`（mock）、`VisitorAPI.js`、`unexpected-error.html`、`visitor-api-requests.html` —— 测试 / 调试辅助页，详见 [测试文档](./TESTING.zh-CN.md)。

---

## 四、选型速查：我的栈该看哪个 demo

| 你的情况 | 先看 demo | 配合 INTEGRATION |
| --- | --- | --- |
| 整页 / 非路由，注入远程 HTML | `remote-offers/test/promo*.html` + README | [§3a](./INTEGRATION.zh-CN.md#3a-远程内容getremoteoffers) |
| 需要消毒后自定义渲染 | secure-offer README | [§3b](./INTEGRATION.zh-CN.md#3b-受保护内容getsecureoffer) |
| AngularJS + ngRoute | `route_change_delay_promise_resolve_demo` | [§4a](./INTEGRATION.zh-CN.md#4a-angularjs1x-ngroute--initroutes推荐天然防-race) |
| AngularJS + UI-Router | `state_change_demo.html` | [§4b](./INTEGRATION.zh-CN.md#4b-angularjs1x-ui-router--initstates推荐) |
| AngularJS + 选择器自动套 | `directive_example.html` | [§4c](./INTEGRATION.zh-CN.md#4c-angularjs1x-mbox-指令自动注入--initdirective) |
| 标签管理器（DTM/Launch） | `angular-dtm-ngroute-directive` | [§4](./INTEGRATION.zh-CN.md#4-场景二路由页面spa-路由切换-) |
| Angular 2+ | `angular2/directive` | [§5b](./INTEGRATION.zh-CN.md#5b-angular-2-mbox) |
| React | `react-component`（注意常驻 vs 重挂） | [§5a / §5c](./INTEGRATION.zh-CN.md#5a-react-target) |
| 想理解 race 怎么发生 | `hash_change_event.html`、`apply_offer.html`（3s 延迟） | [§2](./INTEGRATION.zh-CN.md#2-心智模型四个阶段) |
