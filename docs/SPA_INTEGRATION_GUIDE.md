# SPA 接入实战指南

> 面向接入方的实战文档，覆盖普通页面、路由页面、组件反复挂载等场景的最佳实践。

## 目录

1. [核心概念](#核心概念)
2. [通用接入模式](#通用接入模式)
3. [场景一：普通静态页面](#场景一普通静态页面)
4. [场景二：路由驱动的 SPA 页面](#场景二路由驱动的-spa-页面)
5. [场景三：组件反复挂载](#场景三组件反复挂载)
6. [初始化与销毁边界](#初始化与销毁边界)
7. [避免重复调用](#避免重复调用)
8. [失败回退策略](#失败回退策略)
9. [反模式清单](#反模式清单)
10. [调试检查表](#调试检查表)

---

## 核心概念

### 1. 扩展注册是全局单例

所有扩展通过 `adobe.target.registerExtension()` 注册，注册后扩展暴露在 `adobe.target.ext` 命名空间下。**注册是全局单例操作**：一旦注册，扩展实例在整个页面生命周期内只存在一份。

```js
// 注册后，全局可访问
adobe.target.ext.getRemoteOffers([...]);
adobe.target.ext.angular.initRoutes(app, opts);
adobe.target.ext.getSecureOffer(opts);
```

### 2. 没有内置的销毁/清理 API

**重要**：当前所有扩展均不提供 `destroy()`、`dispose()`、`cleanup()` 或 `teardown()` 方法。这意味着：

- Angular 扩展注册的 `$rootScope.$on` 监听器在整个应用生命周期内持续有效
- React 组件没有 `componentWillUnmount` 清理
- remote-offers 的 MutationObserver 有 30 秒超时自动断开，但无法手动清理

### 3. 内容保护的两种机制

| 机制 | 适用扩展 | 原理 |
|------|---------|------|
| `mboxDefault` CSS 类 | Angular directive / React / Angular2 | 元素添加 `.mboxDefault { visibility: hidden }` 类，offer 应用后移除 |
| `<style>` 注入 | remote-offers | 向 `<head>` 注入 `{selector}{visibility:hidden}` 样式，应用后移除 `<style>` 节点 |

### 4. 内容获取与应用的分离

所有扩展都遵循两步模式：
1. **获取（getOffer / fetchOffer）**：异步请求，可能耗时数百毫秒到数秒
2. **应用（applyOffer）**：将获取到的内容写入 DOM

**竞态风险的根源**就在这两步之间——如果用户在获取完成前切换了页面，旧的获取回调仍会执行，可能将过期内容写入新页面的 DOM。

---

## 通用接入模式

### 初始化时机选择

| 时机 | 适用场景 | 风险 |
|------|---------|------|
| `app.run()` / `app.config()` | Angular 扩展的标准接入 | 低，扩展内部已处理生命周期 |
| `componentDidMount` | React 组件 | 中，需确保 unmount 时不再触发新请求 |
| 路由守卫 / resolve | 手动接入 | 高，需自行处理竞态 |
| `document.ready` | 静态页面 | 低 |

### 选择正确的扩展

```
你的应用使用什么路由方案？
│
├─ AngularJS + ngRoute       → initRoutes()        (angular/ng-route)
├─ AngularJS + UI-Router     → initStates()        (angular/ui-router)
├─ AngularJS + 自定义路由     → initDirective()     (angular/directive)
├─ Angular 2+                → TargetModule [mbox] (angular2/module)
├─ React                     → createTargetComponent (react/component)
├─ 无路由 / 纯静态            → getRemoteOffers() / getSecureOffer()
└─ 远程 HTML 组件加载          → getRemoteOffers()
```

---

## 场景一：普通静态页面

### 适用扩展
- `getRemoteOffers()` — 远程 HTML 内容注入
- `getSecureOffer()` — 需要 HTML 净化的 mbox 内容

### 正确接入

```js
// 页面加载完成后，一次性拉取远程内容
document.addEventListener('DOMContentLoaded', function() {
  adobe.target.ext.getRemoteOffers([
    {
      url: '/partials/promo-banner.html',
      selector: '#promo-container',
      method: 'replace',
      success: function() { console.log('promo applied'); },
      error: function() { console.log('promo failed'); }
    }
  ]);
});
```

### 生命周期说明

```
页面加载 → DOMContentLoaded → getRemoteOffers() → 等待响应 → applyOffer() → 完成
                                                                      ↑
                                                      元素隐藏(visibility:hidden)
                                                      直到 offer 应用或失败
```

### 边界情况

1. **DOM 元素尚未就绪**：如果 `#promo-container` 在 fetch 完成时还不存在，扩展会启动 MutationObserver 监听 DOM 变化，最多等待 30 秒。
2. **同一页面多次调用**：`getRemoteOffers` 不检查重复调用。如果你多次调用且 selector 相同，**后调用的内容会叠加或覆盖先调用的内容**。
3. **静态页面没有"销毁"概念**：页面卸载时浏览器自动清理，无需手动处理。

### 对照示例
参见 `demos/examples/angular/apply_offer.html` — 展示了在静态页面中直接调用 `getOffer` / `applyOffer` 的模式。

---

## 场景二：路由驱动的 SPA 页面

这是**最复杂也最容易出错**的场景。路由切换时核心问题是：**旧的请求在新页面已经渲染后才返回，把过期内容写入新页面的 DOM**。

### 2.1 AngularJS + ngRoute

#### 正确接入

```js
// app.js — 应用初始化时调用一次
adobe.target.ext.angular.initRoutes('myApp', {
  mbox: 'route-mbox',
  selector: '#target-container',
  timeout: 3000,
  allowedRoutesFilter: ['/', '/products'],   // 只对指定路由生效
  disallowedRoutesFilter: ['/admin']          // 排除管理页面
});
```

#### 内部时序（关键）

```
用户点击链接 → $routeChangeStart
                ↓
         resolve 阶段：getOfferPromise() 开始拉取 offer
                ↓
         等待 resolve 完成（路由切换被阻塞）
                ↓
         $routeChangeSuccess → 模板加载 → $viewContentLoaded
                ↓
         applyOfferPromise($route.current.locals.offerData)
                ↓
         offer 内容出现在 DOM 中
```

**为什么 resolve 模式是安全的**：offer 数据绑定在 `$route.current.locals.offerData` 上。即使用户快速切换路由，`$viewContentLoaded` 处理器只读取**当前路由** (`$route.current`) 的 offerData，不会读取旧路由的。

#### 源码对照

```js
// angular/ng-route/src/at-angular-ng-route.js 第 37-45 行
$rootScope.$on('$viewContentLoaded', function () {
  var offerData = $route.current.locals.offerData;  // ← 只取当前路由的数据
  if (offerData) {
    offerService.applyOfferPromise(offerData)
      .catch(function (reason) {
        logger.error('AT applyOffer error: ' + reason);
      });
  }
});
```

#### 已知风险

- `getOffer()` 的回调是全局的，如果底层 at.js 不取消上一个请求，可能存在泄漏
- `allowedRoutesFilter` / `disallowedRoutesFilter` 匹配的是路由路径字符串（如 `/blog`），不是路由名称

#### 对照示例
- `demos/examples/angular/route_change_demo.html` — 基础双路由切换
- `demos/examples/angular/route_change_delay_promise_resolve_demo/` — 带延迟 resolve 的完整示例

### 2.2 AngularJS + UI-Router

#### 正确接入

```js
adobe.target.ext.angular.initStates('myApp', {
  mbox: 'state-mbox',
  selector: '.target-area',
  timeout: 3000
});
```

#### 内部时序

```
用户点击 ui-sref → $transitionCreate
                     ↓
              onCreate 钩子：addResolvable('targetOfferData')
              策略：when=EAGER, async=WAIT（阻塞转换直到 offer 就绪）
                     ↓
              transition 完成 → onSuccess 钩子
                     ↓
              transition.injector().get('targetOfferData') → applyOffer
```

**安全机制**：使用 UI-Router 的 resolvable 机制，offer 数据绑定在 transition 的 injector 上。每次 transition 有独立的 injector，不会混淆新旧数据。

#### 源码对照

```js
// angular/ui-router/src/at-angular-ui-router.js 第 46-53 行
$transitions.onSuccess({}, function (transition) {
  if (transition.getResolveTokens().indexOf('targetOfferData') > -1) {
    var offer = transition.injector().get('targetOfferData');  // ← 取当前 transition 的
    applyOffer(this.offerService, offer, logger);
  }
});
```

#### 对照示例
- `demos/examples/angular/state_change_demo.html`

### 2.3 AngularJS + Directive 模式

#### 正确接入

```js
adobe.target.ext.angular.initDirective('myApp', {
  mbox: 'directive-mbox',
  selector: '.target-slot',         // 匹配到元素后自动注入 mbox 指令
  appendToSelector: false            // false: 把元素本身变成指令; true: 追加 <div>
});
```

#### 内部时序

```
$viewContentLoaded 触发
        ↓
检查：isMboxInjectionAllowed?
  - 路由是否允许？ (routeService.isRouteAllowed)
  - mbox 是否已存在？ (!select('#' + mboxId).length)    ← 防重复
  - 目标元素是否存在？ (select(options.selector).length > 0)
        ↓ (全部通过)
$compile 编译 mbox 指令到目标元素
        ↓
mbox 指令 link 函数：
  pre: element.addClass('mboxDefault')      ← 隐藏元素
  post: getOfferPromise → applyOfferPromise
        .finally: element.removeClass('mboxDefault')  ← 无论成功失败都显示
```

**防重复机制**：directive 模式是**唯一内置防重复注入检查**的扩展。通过检查 `#mboxId` 是否已存在于 DOM 中来防止同一 mbox 被多次注入。

#### 已知风险

- 如果 `$viewContentLoaded` 触发时目标 DOM 元素还没渲染完（常见于懒加载组件），指令注入会失败且不会重试
- `appendToSelector: false` 会覆盖目标元素的 `id` 属性

#### 对照示例
- `demos/examples/angular/directive_example.html`
- `demos/examples/angular-dtm-ngroute-directive/`

### 2.4 Angular 2+

#### 正确接入

```typescript
// app.module.ts
import { TargetModule } from '@adobe/target-ng-module';

@NgModule({
  imports: [BrowserModule, TargetModule],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

```typescript
// app.component.ts
export class AppComponent {
  targetOpts = { mbox: 'myMbox', timeout: 3000 };
}
```

```html
<!-- app.component.html -->
<div [mbox]="targetOpts">默认内容</div>
```

#### 内部时序

```
组件创建 → @Input set mbox(mboxOpts) 被调用
        ↓
addMboxClass(el)       ← 隐藏元素
        ↓
targetService.getOffer(mboxOpts)    ← Promise
        ↓
targetService.applyOffer(offer)
        ↓
removeMboxClass(el)    ← 显示元素
```

**每次 `[mbox]` 输入变化时都会重新触发**——这是 Angular2 directive 的行为。如果父组件在路由切换时重新渲染并传入新的 `targetOpts`，会触发新一轮 getOffer → applyOffer。

#### 已知风险

- **没有取消机制**：如果 `@Input` 在短时间内连续变化（如路由快速切换），旧的 `getOffer` 回调和新的回调都会执行 `applyOffer`，**最后完成的那个会覆盖前面的**
- `applyOffer` 不检查 selector 是否仍然指向当前路由页面的元素

### 2.5 React

#### 正确接入

```jsx
import createTargetComponent from '@adobe/target-react-component';

const Target = createTargetComponent(React, {
  mbox: 'react-mbox',
  timeout: 3000
});

// 在页面组件中使用
function ProductPage() {
  return (
    <Target data-mbox="product-mbox" data-category="shoes">
      默认推荐内容
    </Target>
  );
}
```

#### 内部时序

```
render() → 返回 <div class="mboxDefault">（隐藏状态）
        ↓
componentDidMount → 读取 data-* 属性 → getOffers()
        ↓
getOffer 成功 → applyOffer → 移除 mboxDefault 类（显示）
getOffer 失败 → 移除 mboxDefault 类（显示默认内容）
```

**`shouldComponentUpdate` 返回 `false`**：一旦 Target 更新了 DOM，React 不会再重新渲染这个组件。这是有意设计——防止 React 的 virtual DOM diff 覆盖 Target 写入的内容。

#### Props 变化时重新触发

```jsx
// componentWillReceiveProps 中检查：
// 1. mbox 名称变了？
// 2. timeout 变了？
// 3. params 变了？ (通过 lodash.isEqual 深度比较)
// 只有变了才重新 getOffer
```

#### 已知风险

- **没有 `componentWillUnmount` 清理**：如果组件被卸载时 `getOffer` 还在飞行中，回调仍会执行并尝试操作已被 React 移除的 DOM 节点
- **`shouldComponentUpdate` 始终返回 `false`**：这意味着即使父组件传入了新的 props，组件本身不会重新渲染——但 `componentWillReceiveProps` 仍会被调用并可能触发新的 `getOffer`

---

## 场景三：组件反复挂载

这是 SPA 中最容易踩坑的场景。典型情况：Tab 切换、弹窗开关、条件渲染导致的组件 mount → unmount → mount 循环。

### 问题本质

```
[Tab A 显示] → Target 组件挂载 → getOffer 开始
[切到 Tab B] → Tab A 组件卸载
[切回 Tab A] → Target 组件重新挂载 → 又一次 getOffer
                                       ↓
                    此时上一次的 getOffer 可能还没返回
                    两个回调都会操作同一个 DOM 节点
```

### React 场景的防护方案

```jsx
// 方案一：用 key 强制 重建（推荐用于简单场景）
<Target key={activeTab} data-mbox={`mbox-${activeTab}`}>
  {defaultContent}
</Target>

// 方案二：在外层包装条件渲染（推荐用于弹窗/抽屉）
{isVisible && (
  <Target data-mbox="popup-mbox">
    默认内容
  </Target>
)}
```

### Angular 2+ 场景的防护方案

```typescript
// 使用 *ngIf 控制组件存在
// 每次 *ngIf 从 false → true，directive 会重新走完整生命周期
<div *ngIf="showPanel" [mbox]="{ mbox: 'panel-mbox' }">
  默认内容
</div>
```

### AngularJS Directive 场景

Directive 模式内置了防重复检查（`isMboxInjectionAllowed`），但只检查 **DOM 中是否已存在同 ID 的元素**：

```js
// angular/directive/src/at-angular-directive.js 第 47-51 行
function isMboxInjectionAllowed(routeService, path, options, mboxId) {
  return routeService.isRouteAllowed(path) &&
    !select('#' + mboxId).length &&        // ← 核心防护
    select(options.selector).length > 0;
}
```

**如果组件卸载后 DOM 中不再有该元素，重新挂载时会再次触发**——这是预期行为，不是 bug。

### 反复挂载时的安全建议

| 情况 | 建议 |
|------|------|
| Tab 切换，组件保留在 DOM 中 | 使用 `display: none` 而非条件渲染，避免反复触发 |
| 弹窗反复开关 | 在弹窗内部使用 `[mbox]` 或 `<Target>`，每次打开重新触发是正常的 |
| 列表项动态创建/销毁 | 避免在列表项内嵌入 Target 组件，改为在列表容器级别调用 |
| 快速连续切换 | 添加 debounce 或在 getOffer 成功回调中检查组件是否仍在 DOM 中 |

---

## 初始化与销毁边界

### 初始化：什么该做，什么不该做

```
✅ 该做
├── 在应用启动时（app.run / app.config）调用一次 initRoutes / initStates
├── 在组件挂载后调用 getOffer（React: componentDidMount; Angular2: @Input setter）
├── 确保 at.js 已在页面中加载且 window.adobe.target 存在
└── 为每个 mbox 使用唯一的名称

❌ 不该做
├── 在路由切换回调中手动调用 initRoutes / initStates（它们只需调用一次）
├── 在组件 constructor 中调用 getOffer（DOM 还没就绪）
├── 在 window.load 之前调用（at.js 可能未初始化）
└── 对同一个 selector 同时使用 getRemoteOffers 和 mbox 指令
```

### 销毁：当前的限制与变通

由于没有内置 destroy API，需要自行处理清理：

```js
// React 场景：包装一层清理逻辑
class TargetWrapper extends React.Component {
  componentDidMount() {
    this._mounted = true;
    // 使用原生 Target 组件
  }

  componentWillUnmount() {
    this._mounted = false;
    // 注意：无法取消飞行中的 getOffer 请求
    // 但可以标记，让回调知道组件已卸载
  }

  render() {
    return <Target {...this.props}>{this.props.children}</Target>;
  }
}
```

```js
// AngularJS 场景：在 $destroy 时手动清理 DOM
$scope.$on('$destroy', function() {
  // 移除可能被 MutationObserver 引用的 DOM 元素
  var el = document.querySelector('#my-mbox-dir');
  if (el && el.parentNode) {
    el.parentNode.removeChild(el);
  }
});
```

---

## 避免重复调用

### 各扩展的内置防护对比

| 扩展 | 防重复机制 | 是否安全 |
|------|-----------|---------|
| `initRoutes` (ngRoute) | resolve 绑定到 `$route.current`，只应用当前路由的 offer | ✅ 安全 |
| `initStates` (UI-Router) | resolvable 绑定到 transition injector | ✅ 安全 |
| `initDirective` | 检查 DOM 中是否已有 `#mboxId` 元素 | ⚠️ 部分安全 |
| React `<Target>` | `shouldComponentUpdate` 返回 false | ⚠️ 部分安全 |
| Angular2 `[mbox]` | 无防护 | ❌ 不安全 |
| `getRemoteOffers` | 无防护 | ❌ 不安全 |

### 手动防护模式

#### 模式一：请求去重（适用于 getRemoteOffers）

```js
var pendingRequests = {};

function safeGetRemoteOffers(items) {
  var filtered = items.filter(function(item) {
    if (pendingRequests[item.selector]) {
      console.warn('已有进行中的请求: ' + item.selector);
      return false;
    }
    pendingRequests[item.selector] = true;
    return true;
  });

  if (filtered.length === 0) return;

  // 包装回调以清理标记
  filtered.forEach(function(item) {
    var origSuccess = item.success;
    var origError = item.error;
    item.success = function() {
      delete pendingRequests[item.selector];
      if (origSuccess) origSuccess();
    };
    item.error = function() {
      delete pendingRequests[item.selector];
      if (origError) origError();
    };
  });

  adobe.target.ext.getRemoteOffers(filtered);
}
```

#### 模式二：过期请求丢弃（适用于 React / Angular2）

```jsx
// React 包装组件：丢弃过期请求的结果
class SafeTarget extends React.Component {
  constructor(props) {
    super(props);
    this._requestId = 0;
    this._lastAppliedId = -1;
  }

  render() {
    return <Target ref="target" {...this.props}>{this.props.children}</Target>;
  }
}
```

#### 模式三：路由切换时取消监听（适用于 AngularJS）

```js
// 在不需要 Target 的路由上取消
$rootScope.$on('$routeChangeStart', function(event, next) {
  if (next.disallowTarget) {
    // 设置标志，让 $viewContentLoaded 中的处理器跳过
    $rootScope._skipTargetApply = true;
  }
});
```

---

## 失败回退策略

### 各扩展的失败行为

| 扩展 | 失败时行为 | 用户可见效果 |
|------|-----------|-------------|
| `getRemoteOffers` | 调用 `error` 回调 + `unhideElements` 移除隐藏样式 | 显示默认内容（`<head>` 中注入的隐藏样式被移除） |
| `getSecureOffer` | 调用 `error` 回调 | 取决于接入方实现 |
| ngRoute | `applyOfferPromise` reject → `logger.error` | offer 不出现，页面保持模板默认内容 |
| UI-Router | `applyOfferPromise` reject → `logger.error` | 同上 |
| Directive | `.catch` → `logger.error` + `.finally` 移除 `mboxDefault` | 元素从隐藏变为显示，保留默认内容 |
| React | `error` 回调 → 移除 `mboxDefault` 类 | 显示 `<Target>` 子元素作为默认内容 |
| Angular2 | `.catch` → `console.error` + `removeMboxClass` | 显示 div 内的默认内容 |

### 通用回退模式

```js
// 所有扩展都遵循：失败时显示默认内容
// 确保你的默认内容对用户有意义

// ✅ 好的做法：默认内容是有意义的回退
<div [mbox]="{ mbox: 'promo' }">
  <img src="/default-promo.jpg" alt="默认推广">
</div>

// ❌ 不好的做法：默认内容为空
<div [mbox]="{ mbox: 'promo' }"></div>
```

### 超时配置建议

```js
// timeout 设置为 at.js 默认值或你的业务可接受上限
// 超时后，success 不会调用，走 error 路径

// 建议：为不同场景设置不同超时
var ROUTE_TIMEOUT = 2000;    // 路由 resolve：短超时，别阻塞导航
var COMPONENT_TIMEOUT = 3000; // 组件级别：稍长，用户已在页面
var REMOTE_TIMEOUT = 5000;    // 远程内容：最长，需要额外 HTTP 请求
```

---

## 反模式清单

### 反模式 1：在路由回调中重复初始化

```js
// ❌ 错误：每次路由变化都初始化一次
$rootScope.$on('$routeChangeSuccess', function() {
  adobe.target.ext.angular.initRoutes('myApp', opts);  // 重复注册！
});

// ✅ 正确：只在应用启动时调用一次
adobe.target.ext.angular.initRoutes('myApp', opts);
```

### 反模式 2：混合使用 getRemoteOffers 和 mbox 指令

```html
<!-- ❌ 错误：同一个容器被两种方式操作 -->
<div id="promo" mbox data-mboxname="myMbox"></div>
<script>
  adobe.target.ext.getRemoteOffers([{
    url: '/promo.html',
    selector: '#promo',   // 与上面的指令冲突
    method: 'replace'
  }]);
</script>

<!-- ✅ 正确：每个容器只用一种方式 -->
<div id="promo" mbox data-mboxname="myMbox"></div>
<div id="remote-content"></div>
<script>
  adobe.target.ext.getRemoteOffers([{
    url: '/content.html',
    selector: '#remote-content'
  }]);
</script>
```

### 反模式 3：在 React 组件 unmount 后仍可触发请求

```jsx
// ❌ 错误：快速切换导致旧组件的请求写已卸载的 DOM
function Tabs() {
  const [tab, setTab] = useState('a');
  return (
    <div>
      {tab === 'a' && <Target data-mbox="mbox-a">...</Target>}
      {tab === 'b' && <Target data-mbox="mbox-b">...</Target>}
      <button onClick={() => setTab(tab === 'a' ? 'b' : 'a')}>切换</button>
    </div>
  );
}

// ✅ 改进：保留组件在 DOM 中，用 CSS 控制可见性
function Tabs() {
  const [tab, setTab] = useState('a');
  return (
    <div>
      <div style={{ display: tab === 'a' ? 'block' : 'none' }}>
        <Target data-mbox="mbox-a">...</Target>
      </div>
      <div style={{ display: tab === 'b' ? 'block' : 'none' }}>
        <Target data-mbox="mbox-b">...</Target>
      </div>
    </div>
  );
}
```

### 反模式 4：忽略 at.js 加载状态

```js
// ❌ 错误：不检查 window.adobe.target 是否存在就调用
adobe.target.ext.getRemoteOffers([...]);

// ✅ 正确：先检查
if (window.adobe && window.adobe.target && window.adobe.target.ext) {
  adobe.target.ext.getRemoteOffers([...]);
} else {
  console.warn('at.js 尚未加载');
}
```

### 反模式 5：使用相同 mbox 名称但不同 selector

```js
// ❌ 错误：同一个 mbox 名对应不同容器，点击追踪会混乱
adobe.target.ext.getRemoteOffers([
  { url: '/a.html', selector: '#container-a' },
  { url: '/b.html', selector: '#container-b' }
]);
// 两次调用隐含使用同一个 mbox 名（从 at.js settings 继承）

// ✅ 正确：不同区域用不同 mbox
// 使用 directive 或 React 组件时显式指定不同的 mbox 名
```

---

## 调试检查表

### 接入后验证清单

- [ ] `window.adobe.target` 在控制台中可访问
- [ ] `window.adobe.target.ext` 下能看到已注册的扩展
- [ ] 页面加载后，网络面板中有 mbox 请求
- [ ] offer 应用后，DOM 中目标元素内容已更新
- [ ] 元素没有出现 `mboxDefault` 类残留（说明内容保护已正确解除）
- [ ] `<head>` 中没有残留的 `{visibility:hidden}` `<style>` 标签
- [ ] 路由切换后，新页面显示正确的 offer 而非旧页面内容

### 常见问题排查

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| 元素一直隐藏不显示 | offer 获取失败但 mboxDefault 没移除 | 检查 console 有无 getOffer error；检查 `.finally` / `.catch` 是否执行 |
| 路由切换后显示旧内容 | 竞态条件，旧 offer 覆盖了新 offer | 检查是否使用了无防护的扩展；检查网络面板中请求顺序 |
| 同一元素被注入多次 | initDirective 被重复调用 | 检查初始化代码是否只在 `app.run` 中执行一次 |
| React 组件更新后内容消失 | `shouldComponentUpdate` 返回 false | 这是预期行为；如需响应 props 变化，使用 `data-*` 属性而非 children |
| MutationObserver 30 秒后元素才显示 | selector 在 DOM 中始终不存在 | 检查 selector 拼写；确保目标元素确实在页面中渲染 |

### 浏览器控制台快速诊断

```js
// 检查扩展是否注册成功
console.dir(adobe.target.ext);

// 检查是否有残留的隐藏样式
document.querySelectorAll('head style').forEach(function(s) {
  if (s.textContent.indexOf('visibility:hidden') > -1) {
    console.warn('残留隐藏样式:', s.textContent);
  }
});

// 检查是否有 mboxDefault 类残留
document.querySelectorAll('.mboxDefault').forEach(function(el) {
  console.warn('mboxDefault 残留:', el);
});
```

---

## 对照现有示例速查

| 你的场景 | 对应示例文件 | 使用的扩展 |
|---------|------------|-----------|
| 静态页面注入远程 HTML | `demos/examples/angular/apply_offer.html` | 原生 at.js API |
| AngularJS ngRoute 路由切换 | `demos/examples/angular/route_change_demo.html` | `initRoutes` |
| AngularJS UI-Router 状态切换 | `demos/examples/angular/state_change_demo.html` | `initStates` |
| AngularJS 指令自动注入 | `demos/examples/angular/directive_example.html` | `initDirective` |
| AngularJS + DTM 标签管理器 | `demos/examples/angular-dtm-ngroute-directive/` | `initDirective` |
| AngularJS 延迟 resolve | `demos/examples/angular/route_change_delay_promise_resolve_demo/` | `initRoutes` |
| Angular 2+ directive | `demos/examples/angular2/directive/` | `TargetModule [mbox]` |
| React 组件 | `demos/examples/react-component/` | `createTargetComponent` |
| hashchange 事件触发 | `demos/examples/angular/hash_change_event.html` | 原生 at.js API |
| 点击追踪 | `demos/examples/angular/track_event_example.html` | `trackEvent` |

---

## 附录：API 速查

### 扩展注册（全局单例，只调用一次）

```js
adobe.target.ext.angular.initRoutes(app, opts)   // ngRoute
adobe.target.ext.angular.initStates(app, opts)    // UI-Router
adobe.target.ext.angular.initDirective(app, opts) // Directive
adobe.target.ext.angular.setupCommon(opts)         // Common（被上面三个自动调用）
```

### 内容获取（可多次调用，但需注意防重复）

```js
adobe.target.ext.getRemoteOffers([ {url, selector, success?, error?, method?} ])
adobe.target.ext.getSecureOffer({mbox, params?, timeout?, success, error})
```

### 公共选项（opts 对象）

| 字段 | 类型 | 说明 |
|------|------|------|
| `mbox` | String | mbox 名称，必填 |
| `params` | Object | mbox 参数键值对 |
| `timeout` | Number | 超时毫秒数 |
| `selector` | String | CSS 选择器（directive / remote-offers 使用） |
| `element` | DOM Element | DOM 元素引用（ngRoute / ui-router 使用，与 selector 互斥） |
| `allowedRoutesFilter` | Array | 允许的路由路径白名单（空数组 = 全部允许） |
| `disallowedRoutesFilter` | Array | 禁止的路由路径黑名单 |
| `appendToSelector` | Boolean | directive 模式：追加 vs 替换 |
