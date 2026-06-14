# Adobe Target at.js 扩展 · 单页应用（SPA）接入实战指南

> 面向**接入方**的实战文档。目标是让团队里每个人接出来的写法一致，尤其解决三个高频痛点：
>
> 1. **路由切换后内容错乱**：页面一快切，旧内容把新内容顶掉（异步竞态 race）。
> 2. **远程内容 / 受保护内容写法混在一起**：`getRemoteOffers` 和 `getSecureOffer` 入参、职责完全不同，却经常被互相套用。
> 3. **不知道什么时候该重新拉取、什么时候会重复触发**：每种接法的"一次合法触发"边界不清楚。
>
> 配套文档：[现有示例逐一说明](./EXAMPLES.zh-CN.md) · [测试文档](./TESTING.zh-CN.md)。各扩展自身的 README 仍是参数权威来源，本指南只做"怎么用、什么时候用、别踩什么坑"的横向串联。

---

## 0. 阅读地图

| 你的场景 | 直接看 |
| --- | --- |
| 先搞清楚有哪些扩展、各管什么 | [§1 两条容易混淆的轴](#1-先分清两条轴两类内容--一套框架适配) |
| 想要一个统一的心智模型 | [§2 四阶段心智模型](#2-心智模型四个阶段) |
| 整页加载 / 非路由页面 | [§3 场景一：普通页面](#3-场景一普通页面非路由整页加载) |
| SPA 路由切换（重灾区） | [§4 场景二：路由页面](#4-场景二路由页面spa-路由切换-) |
| React `<Target>` / Angular2 `[mbox]` 反复挂载（重灾区） | [§5 场景三：组件反复挂载](#5-场景三组件反复挂载-) |
| 远程内容 vs 受保护内容怎么选 | [§6 远程 vs 受保护速查](#6-远程内容-vs-受保护内容别再混写) |
| 什么时候算"重复调用" | [§7 不该重复调用的边界总表](#7-不该重复调用的边界总表) |
| 失败了会怎样 | [§8 失败回退一览](#8-失败回退一览) |
| 接入前自查 | [§9 接入前检查清单](#9-接入前检查清单) |

---

## 1. 先分清两条轴：两类"内容" + 一套"框架适配"

这个仓库里的扩展容易混，是因为它们落在**两条不同的轴**上。先把轴分开，后面就不会套错。

### 轴 A：内容怎么来、要不要消毒

| 扩展 | 入口 API | 内容来源 | 是否自动注入 DOM | 是否消毒 |
| --- | --- | --- | --- | --- |
| **remote-offers**（远程内容） | `adobe.target.ext.getRemoteOffers([...])` | 抓取**同域**的远程 HTML 文件（走 `nanoajax`，**不是** at.js `getOffer`） | **是**，扩展直接 `applyOffer` 注入 | 否 |
| **secure-offer**（受保护内容） | `adobe.target.ext.getSecureOffer({...})` | at.js `getOffer` 返回的 offer，再过一遍 Google Caja `html_sanitize` | **否**，把消毒后的内容交给你的 `success` 回调，由你自己写进 DOM | 是 |
| 普通 at.js offer（通过框架适配器） | 见轴 B | at.js `getOffer` | 是，适配器内部 `applyOffer` 到容器 | 否 |

> 一句话区分：**remote-offers 给你"自动注入的远程 HTML 片段"，secure-offer 给你"消毒后的内容字符串、要你自己用"。** 二者都不是"另一种 getOffer"。

### 轴 B：谁来管理 DOM / 生命周期

普通 at.js offer 的注入，按你用的框架选一个适配器：

| 框架 / 路由 | 入口 API | 适用 |
| --- | --- | --- |
| 原生 / 任意框架的整页 | 直接用 at.js `getOffer` + `applyOffer`，或 remote-offers / secure-offer | 普通页面 |
| AngularJS（1.x）`mbox` 指令 | `adobe.target.ext.angular.initDirective(app, opts)` | 用指令或选择器自动套容器 |
| AngularJS（1.x）ngRoute | `adobe.target.ext.angular.initRoutes(app, opts)` | 路由页面（**推荐**，天然防 race） |
| AngularJS（1.x）UI-Router | `adobe.target.ext.angular.initStates(app, opts)` | 路由页面（**推荐**） |
| AngularJS（1.x）公共依赖 | `adobe.target.ext.angular.setupCommon(opts)` | 上面三者的底座（`target.angular.common` 模块，已被自动引入） |
| Angular 2+ | `[mbox]="opts"` 指令（`TargetModule`） | 组件 |
| React | `createTargetComponent(React)` → `<Target data-mbox="...">` | 组件 |

> **两条轴可以叠加**：例如在 React 应用里既能用 `<Target>`（轴 B），也能在某个回调里调 `getSecureOffer`（轴 A）。但**入参和职责不要互相套**——这是误用的头号来源，详见 [§6](#6-远程内容-vs-受保护内容别再混写)。

---

## 2. 心智模型：四个阶段

不管哪种接法，内容交付都可以拆成四个阶段。把每个接法套进这四个阶段，就能判断"何时触发、何时销毁、会不会重复、失败怎么办"。

```
  初始化 init  ──►  触发抓取 fetch  ──►  应用 apply  ──►  销毁/失效 teardown
  (注册扩展/        (异步请求             (写入容器、         (容器消失、
   挂载组件)         getOffer/url)         显示内容)           导航离开)
```

两个贯穿全篇的关键事实：

- **"无闪烁"(flicker-free) 的本质**：容器在 fetch 期间先被**隐藏**（`mboxDefault` 类，或 remote-offers 注入的 `selector{visibility:hidden}` 样式），fetch 成功或失败后**才显示**。所以任何接法在失败时都要记得"取消隐藏"，否则内容会永久消失（各扩展已内置，见 [§8](#8-失败回退一览)）。
- **race（旧顶新）的本质**：fetch 是**异步**的，而 `apply` 的时机和**视图生命周期**不一定同步。当你在路由 A 发起 fetch、还没回来就切到路由 B，A 的 `apply` 晚到、却落进了 B 的 DOM（选择器命中了新视图），于是"旧内容顶掉新内容"。**解决 race 的核心思路只有两种：要么把 fetch 绑定到导航/挂载的生命周期上让框架替你作废过期请求（route resolve / 组件 key），要么在 apply 前自己校验"目标是否还有效"。**

---

## 3. 场景一：普通页面（非路由 / 整页加载）

整页加载意味着每次内容都是**全新文档**，没有"切换"，因此基本不会有 race。这是最简单的场景。

### 3a. 远程内容：`getRemoteOffers`

```javascript
adobe.target.ext.getRemoteOffers([
  {
    url: '/promo1.html',        // 必填，同域 HTML 文件
    selector: '#one',           // 必填，注入目标容器
    method: 'replace',          // 可选：'append'(默认) | 'replace'
    success: function () { /* 该 offer 应用成功 */ },
    error:   function () { /* 抓取失败 */ }
  },
  { url: '/promo2.html', selector: '.two p' } // success/error 可省略
]);
```

四阶段对照：

- **初始化**：必须在 **at.js 加载之后**调用。一次调用可带多个 offer（AEM 等多组件页面尤其适用）。
- **触发抓取**：每个 offer 独立 `nanoajax` 请求其 `url`。
- **应用**：抓到后，若容器已在 DOM 中则立即 `applyOffer`（`append`/`replace`）；若容器**还没出现**，扩展会启动一个 `MutationObserver`，等容器被插入 DOM 时再补上（见 `remote-offers/src/at-remote-offers.js` 的 `onMutation` / `setupObserver`）。
- **失败回退**：非 200 或空响应 → 调用该 offer 的 `error` 回调，并**立即取消隐藏**该容器。`MutationObserver` 最长存活 **30 秒**，超时后断开并把所有仍隐藏的容器取消隐藏（保证内容不会永久隐藏）。
- **不要重复调用**：`offers` / `observing` 是**模块级单例**。再次调用 `getRemoteOffers` 会**整体替换** `offers` 数组（详见 [§7](#7-不该重复调用的边界总表)）。普通页面**只调一次**即可。

> ⚠️ remote-offers 的"单例 + 30s observer"设计是为**整页一次性交付**准备的，**不是**为 SPA 路由里反复调用准备的。在路由里反复手调 `getRemoteOffers` 是 race 的典型来源，见 [§4 反例](#4d-反例手写-getremoteoffers-在每次路由变更里调用)。

### 3b. 受保护内容：`getSecureOffer`

```javascript
adobe.target.ext.getSecureOffer({
  mbox: 'myMbox',               // 必填
  params: { p1: 'v1' },         // 可选
  timeout: 3000,                // 可选
  success: function (offers) {  // 必填！拿到的是“消毒后”的 offer 数组
    offers.forEach(function (o) {
      // 自己决定怎么用 o.content —— 扩展不会替你注入 DOM
      document.querySelector('#slot').innerHTML = o.content;
    });
  },
  error: function (status, err) { /* 必填！ */ }
});
```

四阶段对照：

- **初始化 / 触发**：内部就是 at.js `getOffer`，参数形态与 `getOffer` 完全一致。
- **应用**：成功后扩展用 Google Caja 把每个 `offer.content` **消毒**，再交给你的 `success`。`action === 'customCode'` 的 offer 出于安全会被**清空** `content`（`secure-offer/src/at-secure-offer.js` 约 4864 行）。**注入 DOM 是你自己的事**。
- **失败回退**：`error` **必填**，直接透传 at.js 的错误。
- **重复调用**：`getSecureOffer` 本身**无单例状态**，调用之间互不影响；是否重复纯看你自己的调用逻辑。

---

## 4. 场景二：路由页面（SPA 路由切换） ★

这是"快切顶掉"的重灾区。**结论先行**：能用"把抓取绑定到路由生命周期"的接法，就不要手写在路由回调里反复调 `getOffer`/`getRemoteOffers`。

### 4a. AngularJS（1.x）ngRoute → `initRoutes`（推荐，天然防 race）

```javascript
adobe.target.ext.angular.initRoutes(app, {
  mbox: 'target-global-mbox',
  selector: '#offer-slot',          // 或 element；二选一
  // allowedRoutesFilter: ['/home'], // 可选：只在这些路由参与
  // disallowedRoutesFilter: ['/blog']
});
```

机制（见 `angular/ng-route/src/at-angular-ng-route.js`）：

- 给**每个被允许的路由**注入一个 `resolve.offerData`，其值是 `offerService.getOfferPromise(options)`——也就是说，**进入路由时由路由系统负责发起抓取**。
- 在 `$viewContentLoaded` 时，应用**当前路由**的 `$route.current.locals.offerData`。

四阶段 / 痛点对照：

- **再次触发**：每次导航，路由系统自动重新 resolve。无需手动。
- **为什么不 race**：抓取与**当前路由的 resolve** 绑定。快切到新路由时，应用的是**新路由**自己的 `offerData`，旧路由的 resolve 不会被应用到新视图——**这正是治"旧顶新"的范式**。
- **失败回退**：`getOfferPromise` 把"空 offer / 错误"统一转成 `{error: ...}` 并 **resolve**（不是 reject，见 `angular/common/src/at-angular-common.js` 21–27 行）；随后 `applyOfferPromise` 检测到 `error` 才 reject → 记到 `logger.error`。**视图照常显示**，不会卡住。
- **不该重复调用**：每次导航只 resolve 一次；**别再在控制器里手动 `getOffer` 同一个 mbox**。
- **对照示例**：[`demos/examples/angular/route_change_delay_promise_resolve_demo/js/main.js`](./demos/examples/angular/route_change_delay_promise_resolve_demo/js/main.js) 是**同款范式的手写版**（不依赖扩展），清楚地标了 4 步：① 用 `$q` 封装 `getOffer` 成 promise；② 给每个路由加 `resolve.offerData`；③ 注入控制器；④ `$routeChangeSuccess` 时应用。读这个示例最能理解"为什么 resolve 能防 race"。注意它给 `/blog` 路由**故意不加** resolve——演示了"部分路由不参与"。

### 4b. AngularJS（1.x）UI-Router → `initStates`（推荐）

```javascript
adobe.target.ext.angular.initStates(app, { mbox: 'target-global-mbox', selector: '#offer-slot' });
```

机制与 ngRoute 同源（见 `angular/ui-router/src/at-angular-ui-router.js`）：`$transitions.onCreate` 给被允许的 state 加一个 `targetOfferData` resolvable（`policy: EAGER / WAIT`），`$transitions.onSuccess` 时应用解析到的 offer。防 race 的道理一样——抓取绑定到 transition。对照示例：[`demos/examples/angular/state_change_demo.html`](./demos/examples/angular/state_change_demo.html) + `js/state-change-demo-app.js`。

### 4c. AngularJS（1.x）`mbox` 指令自动注入 → `initDirective`

```javascript
adobe.target.ext.angular.initDirective(app, {
  mbox: 'simpleDirective',
  selector: '.target-slot',     // 可选：自动把 mbox 指令套到匹配元素
  appendToSelector: false        // 可选：true 则在匹配元素后追加 <div mbox>
});
```

机制（见 `angular/directive/src/at-angular-directive.js`）：在 `$viewContentLoaded` 时，若**①路由允许 + ②页面上还没有 `#{mbox}-dir` 这个元素 + ③选择器能匹配到容器**，才注入 `mbox` 指令。

- **去重锁就是 `#{mbox}-dir` 这个 id**：同一页面即使 `$viewContentLoaded` 反复触发，也**不会重复注入**（`isMboxInjectionAllowed` 第 47–51 行）。这是这个接法自带的"不重复调用"保障。
- **已知坑**（README 也写明）：在使用 partial 视图的应用里，`$viewContentLoaded` 触发时**选择器要匹配的 DOM 可能还没渲染出来**，导致指令注不进去（既不闪烁、也不出内容）。这种情况优先改用 [4a 的 resolve 范式](#4a-angularjs1x-ngroute--initroutes推荐天然防-race)。
- **对照示例**：[`demos/examples/angular/directive_example.html`](./demos/examples/angular/directive_example.html) + `js/directive-example.js`（首行 `adobe.target.ext.angular.initDirective(sampleApp)`）。

### 4d. 反例：手写 `getRemoteOffers` 在每次路由变更里调用

❌ **不要这样做**：

```javascript
// 反例：每次切路由都重新抓远程 offer
$rootScope.$on('$routeChangeSuccess', function () {
  adobe.target.ext.getRemoteOffers([{ url: currentRouteOfferUrl(), selector: '#slot' }]);
});
```

为什么会"旧顶新"：

1. 在路由 A 调用 → 发起对 A 的 `url` 的异步抓取；
2. 抓取还没回来，用户切到路由 B，B 的调用**整体替换**了模块级 `offers` 数组；
3. A 的请求晚到：它的回调持有自己的 `offer` 闭包，发现 `#slot`（现在是 B 视图里的）已存在，于是**把 A 的内容 `apply` 进了 B 的视图** → 旧顶新。
4. 即便没命中上一条，B 的 `MutationObserver`（`onMutation`）也只遍历**被替换后的新 `offers`**，A 的状态已游离，行为更难预期。

✅ **正确做法**：

- 路由场景改用 [§4a/4b 的 resolve 范式](#4a-angularjs1x-ngroute--initroutes推荐天然防-race)，让框架替你作废过期抓取；
- 如果内容确实是"远程 HTML 片段"而必须用 remote-offers，则把它当作**整页一次性**资源（[§3a](#3a-远程内容getremoteoffers)），不要在导航回调里反复调用；当前实现**没有取消（cancel）API**，所以无法安全地中途作废一次 `getRemoteOffers`。

### 4e. React Router

React 里"路由页面"本质上就是"组件随路由挂载/卸载"，请直接看 [§5](#5-场景三组件反复挂载-)。

---

## 5. 场景三：组件反复挂载（React `<Target>` / Angular2 `[mbox]`） ★

组件被路由或条件渲染**反复挂载/卸载**时，是另一个 race 重灾区：异步 `getOffer` 还没回来组件就被卸载，回调写进了已失效的容器。

### 5a. React `<Target>`

```javascript
import createTargetComponent from '@adobe/target-react-component';
const Target = createTargetComponent(React);

// data-mbox 必填；额外 data-* 会作为 mbox 参数；data-timeout 可选
<Target data-mbox="simpleDirective" data-param1="v1" data-timeout="3000">
  默认内容（抓取/失败时显示）
</Target>
```

行为（见 `react/component/src/main.js6` 与 `component.jsx`）：

- **初始化**：`componentDidMount` 时调一次 `getOffer` + `applyOffer`，成功/失败后移除 `mboxDefault` 类显示内容。
- **再次触发**：只在 `componentWillReceiveProps` 且 **mbox / timeout / params 真的变化**时才重新抓取（`haveOptionsChanged`）。`shouldComponentUpdate` 恒为 `false`——**Target 接管了这块 DOM，React 不再更新它**。
- **`mboxEdit` 模式**：URL 带 `mboxEdit` 时跳过抓取（供 Target 可视化编辑器使用）。
- **销毁 / race**：组件**没有取消逻辑**。若在 `getOffer` 返回前组件已卸载，`success` 仍会执行，写进**已卸载组件的 `targetDiv` ref**（陈旧/无效 DOM）。这就是快切重挂时的竞态。
- **"不该重复调用"的边界（很多人在这里误解）**：**同样的 mbox/params 的重渲染不会触发重新抓取**。想强制刷新，必须改变 `data-mbox` / 某个 `data-*` 参数 / `data-timeout`。

> ⚠️ **示例的关键提醒**：[`demos/examples/react-component`](./demos/examples/react-component/) 里 `<Target>` 写在 `App.js`（布局组件，**全程常驻**，不随 `/view1`↔`/view2` 路由重挂），`View1`/`View2` 里只是**静态 `.offer` div**。所以这个 demo **演示不到**"组件随路由反复挂载"的 race。如果你把 `<Target>` 放进 `View1`/`View2` 这种路由视图里，才会遇到重挂竞态——届时请配合下面的"缓解建议"。详见 [EXAMPLES](./EXAMPLES.zh-CN.md#react-组件示例)。

### 5b. Angular 2+ `[mbox]`

```typescript
// app.module.ts: imports: [ ..., TargetModule ]
// 组件:
targetOpts = { mbox: 'simpleDirective' /*, params, timeout */ };
```
```html
<div [mbox]="targetOpts">默认内容</div>
```

行为（见 `angular2/module/src/target.directive.ts` / `target.service.ts`）：

- **初始化 / 再次触发**：`@Input() set mbox` 这个 setter 在**绑定值的引用变化**时执行 `getOffer`(Promise) → `applyOffer` → 移除 `mboxDefault`。
- **失败回退**：`TargetService.getOffer` 在没有 `mbox` 或返回空 offer 时 `reject`；指令链的 `.catch` 仅 `console.error` 并取消隐藏。
- **销毁 / race**：同样**没有取消**；in-flight 的 promise 不会因组件销毁而中止。
- **"不该重复调用"的边界**：
  - **就地 mutate 同一个对象不会触发**（Angular 默认按引用比较输入）——想刷新就**换一个新对象**；
  - 反过来，**每次变更检测都 `new` 一个对象会导致 setter 反复触发**（thrash），白白重复抓取。

### 5c. 组件重挂 race 的缓解建议（接入方代码层面）

> 以下是**接入方在自己应用里**的做法，不涉及修改扩展源码：

- **让容器/组件与路由强绑定**：给路由视图组件设置与路由相关的 `key`（React）或确保 Angular 在导航时确实销毁旧组件，保证"卸载即作废"，新视图拿到的是干净的容器。
- **避免极短时间反复切换**同一个 mbox 的挂载点（例如防抖路由切换）。
- **必要时在 `success` 回调里自校验**：写入前判断目标 DOM 是否仍在 `document` 中、组件是否仍挂载，再决定是否 apply。这一步是你应用层的防御，扩展本身不提供。

---

## 6. 远程内容 vs 受保护内容：别再混写

| | **remote-offers**（远程内容） | **secure-offer**（受保护内容） |
| --- | --- | --- |
| 入口 | `getRemoteOffers([ {…}, {…} ])` | `getSecureOffer({ … })` |
| 入参形态 | **数组**，每项一个远程 offer | **单个对象**，同 at.js `getOffer` |
| 关键字段 | `url` + `selector`（都必填） | `mbox`（必填） |
| 内容从哪来 | 同域远程 HTML 文件 | at.js `getOffer` 的 offer |
| 是否自动注入 DOM | **是**（`append`/`replace`） | **否**，交给 `success` 回调 |
| `success` / `error` | **可选** | **必填** |
| 是否消毒 | 否 | 是（Google Caja） |
| 状态 | 模块级单例（`offers`/`observing`） | 无内部状态 |
| 典型用途 | AEM 等"多远程组件一次注入"、整页 | 需要对 offer 内容做 XSS 消毒后自定义渲染 |

**三个最常见的误用：**

1. 给 `getRemoteOffers` 传 `mbox`——它要的是 `url` + `selector`，缺一会被 `logger.error('Missing URL or selector')` 跳过该项。
2. 给 `getSecureOffer` 传 `url` / `selector`——它要的是 `mbox`；`url`/`selector` 会被忽略，也不会注入任何 DOM。
3. 以为 `getSecureOffer` 会自动把内容显示出来——**不会**。它只把消毒后的 `content` 交给 `success`，注入是你的事。

> 另外记住：`getSecureOffer` 对 `action === 'customCode'` 的 offer 会**清空 content**（安全策略）。如果你依赖 customCode offer 的内容，secure-offer 不是合适的通道。

---

## 7. "不该重复调用"的边界总表

| 接法 | 一次"合法触发"的定义 | 重复调用会怎样 | 去重锁是什么 |
| --- | --- | --- | --- |
| `getRemoteOffers` | 整页加载时调一次 | **整体替换**模块级 `offers`；旧的 in-flight 请求游离，易致旧顶新 | **无锁**——靠你"整页只调一次" |
| `getSecureOffer` | 按业务需要 | 互不影响（无内部状态） | 无（也不需要） |
| React `<Target>` | 挂载一次 + 参数变化时 | 同 mbox/params 的重渲染**不触发**；只有变化才重抓 | `haveOptionsChanged`（mbox/timeout/params 比较） |
| Angular2 `[mbox]` | 绑定对象**引用变化**时 | mutate 同对象不触发；每次 `new` 对象会**反复触发** | 输入引用比较 |
| AngularJS 指令 `initDirective` | 每页注入一次 | `$viewContentLoaded` 反复触发也不重复注入 | DOM 里的 `#{mbox}-dir` id |
| AngularJS `initRoutes` / `initStates` | 每次导航 resolve 一次 | 框架自动管理；**别再手动 `getOffer` 同 mbox** | 路由 resolve / transition resolvable |

---

## 8. 失败回退一览

所有接法都遵循同一条**底线保证：无论抓取成功还是失败，容器最终都会被显示，不会因为失败而永久隐藏 / 卡白。**

| 接法 | 失败时发生什么 | 内容最终可见？ |
| --- | --- | --- |
| `getRemoteOffers` | 非 200/空 → `error` 回调 + 立即取消隐藏该容器；observer **30s 超时**后取消所有隐藏 | ✅ |
| `getSecureOffer` | 透传 at.js `error`（**必填**） | 由你的 `error` 决定（请保证回退到默认内容） |
| React `<Target>` | `getOffer` error → 记日志 + 移除 `mboxDefault`，显示默认子节点 | ✅ |
| Angular2 `[mbox]` | `.catch` → `console.error` + 移除 `mboxDefault` | ✅ |
| AngularJS 全家桶 | `getOfferPromise` 把错误/空 offer 转成 `{error}`；`applyOfferPromise` reject → `logger.error`；视图照常加载 + 移除 `mboxDefault` | ✅ |

> 接入要点：**永远在容器里写"默认内容"**（remote-offers 是容器原有内容，组件类是子节点 / 默认文案）。这是失败回退的兜底。

---

## 9. 接入前检查清单

- [ ] **at.js 先于扩展加载**（React 组件、Angular 适配器都依赖 `window.adobe.target` 已就绪）。
- [ ] **每个调用都给了 `mbox`**（除了 remote-offers 用 `url`+`selector`）；缺 mbox 会导致点击跟踪失效并报错。
- [ ] **选对了扩展**：要消毒内容 → secure-offer；要远程 HTML 片段 → remote-offers；普通个性化 offer → 框架适配器（[§1](#1-先分清两条轴两类内容--一套框架适配)）。
- [ ] **选对了场景范式**：普通页 → 一次性调用；路由页 → resolve 范式（[§4a/4b](#4a-angularjs1x-ngroute--initroutes推荐天然防-race)）；组件 → 组件适配器（[§5](#5-场景三组件反复挂载-)）。
- [ ] **没有在路由回调里反复手调 `getRemoteOffers`**（[§4d](#4d-反例手写-getremoteoffers-在每次路由变更里调用)）。
- [ ] **想强制刷新时方式正确**：React 改 `data-*`；Angular2 换绑定对象引用（[§7](#7-不该重复调用的边界总表)）。
- [ ] **每个容器都有默认内容**作为失败回退（[§8](#8-失败回退一览)）。
- [ ] **组件反复挂载的页面**评估过 race，必要时加了应用层自校验（[§5c](#5c-组件重挂-race-的缓解建议接入方代码层面)）。

---

## 10. 延伸阅读

- [现有示例逐一说明](./EXAMPLES.zh-CN.md)：每个 demo 演示什么、怎么跑、对应哪类场景、有什么坑。
- [测试文档](./TESTING.zh-CN.md)：各扩展测试怎么跑、覆盖了哪些行为、还有哪些缺口。
- 各扩展 README（参数权威来源）：[remote-offers](./remote-offers/README.md) · [secure-offer](./secure-offer/README.md) · [react/component](./react/component/README.md) · [angular2/module](./angular2/module/README.MD) · [angular/ng-route](./angular/ng-route/README.md) · [angular/ui-router](./angular/ui-router/README.md) · [angular/directive](./angular/directive/README.md) · [angular/common](./angular/common/README.md)
- 上游官方资料：[at.js extensions Wiki](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/wiki)
