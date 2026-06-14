# 测试文档

> 配套 [SPA 接入实战指南](./INTEGRATION.zh-CN.md) 与 [现有示例说明](./EXAMPLES.zh-CN.md)。本文说明：**各扩展的自动化测试怎么跑、覆盖了哪些行为、哪些没覆盖**，以及——最关键的——**为什么"快切顶掉/重复调用/失败回退"这些痛点恰恰落在测试覆盖的盲区里**，接入方应当如何手动补测。

---

## 一、整体情况

7 个核心扩展用的是同一套测试栈：

| 模块 | 测试框架 | 浏览器 | spec 文件 | 用例数 | at.js 如何被 mock |
| --- | --- | --- | --- | --- | --- |
| remote-offers | Jasmine + Karma | PhantomJS（headless，`singleRun`） | `test/at-remote-offers.spec.js` | 1 | **不 mock 抓取**：真实 `applyOffer` + Karma 静态服务器真抓 `promo*.html` |
| secure-offer | Jasmine + Karma | PhantomJS | `test/at-secure-offer.spec.js` | 4 | 假 `getOffer` 同步回调 `JSON.parse(testOffer)` |
| react/component | Jasmine + Karma | PhantomJS | `test/component.spec.js` | 1 | 假 `getOffer` 同步回调 `'<p>Sample Offer</p>'` |
| angular/common | Jasmine + Karma | PhantomJS | `test/at-angular-common.spec.js` | 4 | 假 `getOffer` + jasmine spy `$q` |
| angular/directive | Jasmine + Karma | PhantomJS | `test/at-angular-directive.spec.js` | 4 | 假 `getOffer` 同步回调 |
| angular/ng-route | Jasmine + Karma | PhantomJS | `test/at-angular-ng-route.spec.js` | 2 | 假 `getOffer` 同步回调 |
| angular/ui-router | Jasmine + Karma | PhantomJS | `test/at-angular-ui-router.spec.js` | 2 | 假 `getOffer` 同步回调 |
| angular2/module | （`tsc && karma start`） | — | **无** | 0 | 仓库内无 karma.conf / 无 .spec.ts，**无可运行单测** |

> 此外两个**源码型 demo** 也带测试：`demos/examples/react-component`（react-scripts + jsdom，`App.test.js` 冒烟）、`demos/examples/angular2/directive`（`ng test` + Chrome，`app.component.spec.ts`）。

---

## 二、怎么跑

### 通用：remote-offers / secure-offer / angular {common, directive, ng-route, ui-router}
```bash
cd <module>          # 例如 cd remote-offers
npm install
npm test             # = gulp 默认任务 → lint + 打包 + karma 单跑(PhantomJS)
```
- `npm test` 走 gulp 的 `default → test` 任务：`gulpSequence('lint', 'pack', 'test:run')`，karma 以 `singleRun` 跑一遍即退出。
- **交互调试**（在真实 Chrome 里看用例、可断点）：
  ```bash
  npx gulp test:debug   # karma: singleRun:false, browsers:['Chrome'], reporters:['kjhtml']
  ```

### react/component（注意：spec 读取的是构建产物 `dist/`）
```bash
cd react/component
npm install
npm run build        # 必须先构建：spec 里 require('../dist/target-react-component')
npm test             # = gulp test → karma 单跑(PhantomJS)
# 调试： npx gulp test:debug   (Chrome)
```
> ⚠️ 直接 `npm test` 而不先 `build`，会因为 `dist/` 不存在 / 过期而失败。

### angular2/module
```bash
cd angular2/module
npm test             # = tsc && karma start
```
> ⚠️ 本仓库当前状态下，`angular2/module` **没有** `karma.conf.js`，`src/` 里也**没有 `.spec.ts`**——该命令没有可运行的单测。该指令/服务的实际行为，目前只能通过 `demos/examples/angular2/directive` 的 `app.component.spec.ts` 间接验证。

### demo 自带测试
```bash
# React 组件 demo（冒烟）
cd demos/examples/react-component && npm install && npm test   # react-scripts test --env=jsdom

# Angular2 指令 demo
cd demos/examples/angular2/directive && npm install && npm test # ng test（Chrome）
```

### ⚠️ PhantomJS 注意
核心扩展默认浏览器是 **PhantomJS**（早已停止维护）。在较新的环境里可能装不上或跑不起来。遇到这种情况，用 `npx gulp test:debug` 走本地 **Chrome**，或自行把 `karma.conf.js` 的 `browsers` 换成 `ChromeHeadless`（属于运行环境调整，不在本接入文档的改动范围内）。这些扩展本身就标注为"work-in-progress、不保证跟最新 at.js 同步"，测试栈偏旧属正常。

---

## 三、Mock 机制（决定了测试"能"覆盖什么）

每个模块的 `test/*.testutil.js` 都伪造了一个 `adobe.target`：

- `registerExtension(...)`：把扩展接进 `adobe.target.ext`，并注入假的 `settings`（含 `visibility:hidden` 等）和 `logger`(=console)。
- `getOffer(opts)`：**同步**调用 `opts.success(...)`：
  - 多数模块回调字符串 `'<p>Sample Offer</p>'`；
  - secure-offer 回调 `JSON.parse(testOffer)`，`testOffer` 由每个用例临时设置（用于注入恶意 HTML / customCode / 多 offer）。
- `applyOffer(opts)`：**空操作**（no-op）。

**这套 mock 的三个直接后果（务必理解）：**

1. 测试验证的是"**扩展有没有把 at.js 接对**"，**不是**真实网络 / 真实 Target 行为。
2. `getOffer` 是**同步**的 → **真实异步竞态（race）测不到**。这就是为什么"快切顶掉"只在真实（异步）环境暴露。
3. `applyOffer` 是空操作 → 大多数模块**不校验真实 DOM 写入**（唯一例外是 remote-offers，它用真实 `applyOffer` + 真实抓取）。

---

## 四、各模块覆盖的行为（逐条）

### 1. remote-offers（`at-remote-offers.spec.js`）
- 在 body 插入 `#one`/`#two` 后，一次 `getRemoteOffers` 抓 `promo1.html`（`replace`→`#one`）和 `promo2.html`（`append`→`#two`），2s 后断言：
  - `applyOffer` 被调用；
  - `#one` innerHTML === `<h1>Promo 1</h1>`（replace 生效）；
  - `#two` 有 1 个子节点，内容 `<h2>Promo 2</h2>`（append 生效）。
- ✅ 覆盖：初始化、**真实抓取**、`append` vs `replace`、成功路径。
- ❌ 未覆盖：失败/`error` 回调、**MutationObserver 延迟应用**（容器后到才注入）、缺 `url`/`selector` 校验、30s observer 超时、**重复调用导致 `offers` 被覆盖**的行为。

### 2. secure-offer（`at-secure-offer.spec.js`，`describe('greeter')`）
- 4 个用例，逐一断言消毒结果：
  - `customCode` offer → `content` 被清空为 `''`；
  - HTML offer → 去掉 `onclick` / `expression(...)` / `javascript:` / `<script>` / 危险 `href`，得到固定的 `sanitizedHtml`；
  - 各 action（`setContent`/`prependContent`/`appendContent`/`replaceContent`）的 offer 均被消毒；
  - 多个 offer 全部被消毒。
- ✅ 覆盖：消毒正确性、customCode 清空、多 offer。
- ❌ 未覆盖：`error` 回调路径、缺 `mbox`、`success`/`error` 必填的约束、`timeout`/`params` 透传。

### 3. react/component（`component.spec.js`）
- 针对**构建产物** `../dist/target-react-component`，用 `React.addons.TestUtils.renderIntoDocument` 渲染 `<Target data-mbox="myMbox">`，断言：不抛错，且 `getOffer`、`applyOffer` 都被调用。
- ✅ 覆盖：挂载即抓取并应用（初始化）。
- ❌ 未覆盖：**prop 变化重抓**（`componentWillReceiveProps`/`haveOptionsChanged`）、**卸载**、`mboxEdit` 模式、`default-mbox` 守卫报错、`mboxDefault` 显隐。

### 4. angular/common（`at-angular-common.spec.js`）
- 用 jasmine spy 伪造 `$q`。4 个用例：
  - `target.angular.common` 模块被创建；
  - `getOfferPromise` → 调 `$q.defer` + `getOffer` + `deferred.resolve`，返回 promise；
  - `applyOfferPromise` → **不**调 `$q.defer`，调 `applyOffer` + `resolve`；
  - `isRouteAllowed`：空过滤器→`true`；命中 `allowedRoutesFilter`→`true`；命中 `disallowedRoutesFilter`→`false`；`allowedRoutesFilter` 置空且仍在 disallowed→`false`。
- ✅ 覆盖：promise 包装、路由 allow/deny 过滤逻辑。
- ❌ 未覆盖：空 offer → `{error}` 分支、`getOfferPromise` 的 error 分支、`applyOfferPromise` 因 `error` 而 reject。

### 5. angular/directive（`at-angular-directive.spec.js`）
- 两组用例：
  - `<h1 mbox>`：digest 后 `getOffer`+`applyOffer` 被调用；**`mboxDefault` digest 前存在、之后被移除**（全套测试里**唯一**显式验证"先隐藏后显示"的用例）。
  - 选择器自动转换：`selector:'h1'` + `$viewContentLoaded` → 把 `h1` 变成 `mbox` 指令（带 `mbox` 属性 + `data-mboxname='myMbox'`）；`appendToSelector:true` → 在后面追加一个带 `mbox` 的 `DIV`。两者 digest 后都触发 `getOffer`+`applyOffer`。
- ✅ 覆盖：指令应用、显隐、选择器自动注入（替换 / 追加）、`data-mboxname` 接线。
- ❌ 未覆盖：`#{mbox}-dir` **去重**（不重复注入）、路由过滤、partial 视图时机 bug（README 已知问题）、error 路径。

### 6. angular/ng-route（`at-angular-ng-route.spec.js`）
- mock `getOffer` 回 `'<p>Sample Offer</p>'`。导航到 `/` 与 `/blog` 各一例，断言：`templateUrl` 正确、`$route.current.locals.offerData.offer === '<p>Sample Offer</p>'`、且 `getOfferPromise`/`applyOfferPromise`/`getOffer`/`applyOffer` 全部被调用。
- ✅ 覆盖：路由 `resolve` 接线 → offerData 解析 → 视图加载后应用；两个路由各自触发（再次触发）。
- ❌ 未覆盖：error/空 offer、`allowedRoutesFilter`、去重、**快切 race**（mock 同步，测不到）。

### 7. angular/ui-router（`at-angular-ui-router.spec.js`）
- `$state.go('home')` / `('blog')` 各一例，断言 state 名 / `templateUrl`、`#offer` 元素内容（home 为 `'<p>Sample Offer</p>'`，**blog 为 `'<p>Sample Offer</p><p>Sample Offer</p>'`**，即该用例下内容出现了累加），以及四类调用都发生。
- 注：直接读取 resolve 结果（`locals.globals.offerData`）的断言在源码里是**被注释掉**的——说明当时较难直接拿到解析值。
- ✅ 覆盖：state `resolve` + transition 应用；两个 state。
- ❌ 未覆盖：同 ng-route；另外 blog 用例的"内容累加"提示了重复应用未被当作问题处理。

### 8. angular2/module
- 见[第二节](#二怎么跑)：本仓库内**无可运行单测**。

---

## 五、测试覆盖 × 接入痛点（最该看的一节）

把上面的"未覆盖"和你遇到的三个痛点对上，就能明白**为什么照着 demo / 跑过测试也会接错**——因为这些痛点正好在自动化测试的盲区：

| 接入痛点 | 自动化测试覆盖情况 | 为什么 | 对照 |
| --- | --- | --- | --- |
| **路由快切，旧内容顶掉新内容** | **几乎为零** | mock 的 `getOffer` 是**同步**的，制造不出"晚到的响应落进新视图"的时序 | [INTEGRATION §2 / §4d / §5](./INTEGRATION.zh-CN.md#2-心智模型四个阶段) |
| **重复调用 / 去重边界** | **基本没测** | remote-offers 覆盖、React `haveOptionsChanged`、`#mbox-dir` 锁、Angular2 引用比较都**没有专门用例** | [INTEGRATION §7](./INTEGRATION.zh-CN.md#7-不该重复调用的边界总表) |
| **失败回退（错误/空 offer）** | **很弱** | 多数模块的 `error` / 空 offer 分支没有用例（仅 secure-offer 测了消毒、common 测了过滤） | [INTEGRATION §8](./INTEGRATION.zh-CN.md#8-失败回退一览) |
| 远程 vs 受保护混写 | 不涉及 | 属用法层面，测试不会拦住你传错参 | [INTEGRATION §6](./INTEGRATION.zh-CN.md#6-远程内容-vs-受保护内容别再混写) |

### 接入方应补的最小**手动**验证清单
自动化测试拦不住的，靠这几步在真实（或带网络延迟的 mock）环境里手测：

- [ ] **路由快切**：在路由 A 的抓取**尚未返回**时迅速切到 B，确认 **B 的内容不被 A 的内容污染**（[场景二](./INTEGRATION.zh-CN.md#4-场景二路由页面spa-路由切换-)）。
- [ ] **组件重挂**：快速来回切换挂载 `<Target>` / `[mbox]` 的路由，确认无**陈旧内容**残留、无控制台报错（[场景三](./INTEGRATION.zh-CN.md#5-场景三组件反复挂载-)）。
- [ ] **失败回退**：断网或故意给一个**错误/不存在的 mbox**，确认容器**最终可见**并显示**默认内容**，不卡白（[§8](./INTEGRATION.zh-CN.md#8-失败回退一览)）。
- [ ] **去重**：在同一页对同一 mbox 触发两次（React 同参重渲染、Angular2 mutate 同对象、指令重复 `$viewContentLoaded`），确认**不会**重复抓取/重复注入（[§7](./INTEGRATION.zh-CN.md#7-不该重复调用的边界总表)）。
- [ ] **选对扩展**：确认没把 `mbox` 传给 `getRemoteOffers`、也没把 `url`/`selector` 传给 `getSecureOffer`（[§6](./INTEGRATION.zh-CN.md#6-远程内容-vs-受保护内容别再混写)）。

> 模拟网络延迟的小技巧：在本地 mock 的 `getOffer` 里用 `setTimeout` 把 `success` 延后几百毫秒，再快速切路由/切组件——就能把"同步 mock 测不到的 race"在本地复现出来。`demos/examples/angular/apply_offer.html` 里那段 `setTimeout(…, 3000)` 就是同样的思路。

---

## 六、延伸阅读
- [SPA 接入实战指南](./INTEGRATION.zh-CN.md) · [现有示例说明](./EXAMPLES.zh-CN.md)
- 各扩展 README（参数权威来源）见仓库各子目录。
