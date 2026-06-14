# 测试指南

> 本文档说明各扩展模块的测试策略、Mock 模式以及如何为新场景补充测试。

## 目录

1. [测试架构总览](#测试架构总览)
2. [Mock 基础设施](#mock-基础设施)
3. [各模块测试说明](#各模块测试说明)
4. [补充新场景测试模板](#补充新场景测试模板)
5. [运行测试](#运行测试)

---

## 测试架构总览

所有模块共享统一的测试技术栈：

| 工具 | 用途 |
|------|------|
| **Jasmine** | 断言库 + 测试组织（describe / it / beforeEach） |
| **Karma** | 测试运行器，管理浏览器启动与文件加载 |
| **PhantomJS / Chrome** | 浏览器执行环境 |

### 文件组织

```
<module>/
├── src/                          # 源码
├── test/
│   ├── <module>.spec.js          # 测试用例
│   ├── <module>.testutil.js      # Mock 基础设施（模拟 adobe.target 命名空间）
│   └── *.html                    # HTML 模板 fixture（部分模块）
├── karma.conf.js                 # Karma 配置
└── package.json
```

### 测试覆盖矩阵

| 模块 | 测试文件 | 覆盖的核心行为 |
|------|---------|---------------|
| angular/common | `at-angular-common.spec.js` | 模块创建、getOfferPromise、applyOfferPromise、路由过滤 |
| angular/directive | `at-angular-directive.spec.js` | mbox 指令注入、mboxDefault 类切换、自动元素转换 |
| angular/ng-route | `at-angular-ng-route.spec.js` | 路由切换时 getOffer + applyOffer 调用 |
| angular/ui-router | `at-angular-ui-router.spec.js` | 状态切换时 getOffer + applyOffer 调用 |
| remote-offers | `at-remote-offers.spec.js` | 远程 offer 获取、DOM 注入（replace / append） |
| secure-offer | `at-secure-offer.spec.js` | customCode 移除、HTML 净化、多种 action 类型净化 |
| react/component | `component.spec.js` | 组件渲染时 getOffer + applyOffer 调用 |

### 当前未覆盖的场景（已知缺口）

| 场景 | 影响 | 建议补充 |
|------|------|---------|
| 快速路由切换竞态 | 旧 offer 覆盖新 offer | ng-route / ui-router 模块 |
| getOffer 失败时的回退行为 | mboxDefault 类是否正确移除 | directive / react 模块 |
| getOffer 超时 | 超时后元素状态 | 所有模块 |
| React componentWillReceiveProps 触发 | props 变化后是否重新请求 | react 模块 |
| remote-offers MutationObserver 超时 | 30 秒后元素是否取消隐藏 | remote-offers 模块 |
| Angular2 directive @Input 连续变化 | 竞态行为 | angular2 模块（目前无测试） |
| directive 重复注入防护 | isMboxInjectionAllowed 边界 | angular/directive 模块 |

---

## Mock 基础设施

### 核心模式：buildNamespace + registerExtension 模拟

所有 Angular 模块的 `testutil.js` 文件共享同一套 Mock 模式，核心是模拟 `adobe.target.registerExtension` 的行为：

```js
// 1. 构建嵌套命名空间的工具函数
function buildNamespace(base, name, value) {
  var parts = name.split('.');
  for (var i = 0; i < parts.length - 1; i++) {
    var part = parts[i];
    base[part] = base[part] || {};
    base = base[part];
  }
  base[parts[parts.length - 1]] = value;
}

// 2. 模拟 adobe.target 命名空间
var adobe = {
  target: {
    ext: {},
    registerExtension: function (params) {
      // 模拟 at.js 注入 settings 和 logger 模块
      var exposedModules = {
        settings: {
          defaultContentHiddenStyle: 'visibility:hidden;',
          defaultContentVisibleStyle: 'visibility:visible;',
          bodyHiddenStyle: 'body{display:none}',
          bodyHidingEnabled: true,
          globalMboxAutoCreate: false,
          timeout: 5000,
          pollingAfterDomReadyTimeout: 2000
        },
        logger: console
      };

      var args = [];
      params.modules.forEach(function (elem) {
        args.push(exposedModules[elem]);
      });

      // 调用 register 函数，将返回值挂到 ext 命名空间
      buildNamespace(adobe.target.ext, params.name, params.register.apply(null, args));
    },
    // 3. Mock getOffer：同步调用 success 回调
    getOffer: function (opts) {
      var offer = '<p>Sample Offer</p>';
      opts.success(offer);
    },
    // 4. Mock applyOffer：空实现（可被 spyOn 拦截）
    applyOffer: function (opts) {
    }
  }
};
```

### Mock 的关键设计决策

1. **`getOffer` 是同步的**：在 Mock 中 `opts.success(offer)` 被同步调用，这意味着测试中不需要处理异步等待。真实场景中 `getOffer` 是异步的，这是一个简化的 Mock。

2. **`applyOffer` 是空函数**：不实际操作 DOM。测试通过 `spyOn(adobe.target, 'applyOffer')` 来验证它被调用了，但不验证 DOM 变化（remote-offers 除外）。

3. **`settings` 提供完整的配置对象**：模拟 at.js 内部 settings 模块的所有字段，确保扩展初始化代码不会因为缺少配置字段而报错。

---

## 各模块测试说明

### angular/common

**测试文件**：`angular/common/test/at-angular-common.spec.js`

**Mock 依赖**：`at-angular-common.testutil.js`（提供 `adobe` 全局变量）

**测试策略**：

```js
// 1. 在 spec 顶层调用 setupCommon 注册模块
adobe.target.ext.angular.setupCommon({mbox: 'myMbox'});

// 2. 使用 angular.module() 加载模块
beforeEach(module('target.angular.common'));

// 3. 通过 inject() 获取 service 实例进行断言
it('getOfferPromise should return getOffer promise', inject(function (offerService, $q) {
  var promise = offerService.getOfferPromise({});
  expect(adobe.target.getOffer).toHaveBeenCalled();
  expect(qDeferred.resolve).toHaveBeenCalled();
}));
```

**$q Mock 模式**：common 模块的测试使用自定义的 `$q` Mock 而非 Angular 内置的 `$q`，以便精确控制 Promise 行为：

```js
beforeEach(module('target.angular.common', function ($provide) {
  qDeferred = jasmine.createSpyObj('deferred', ['resolve', 'reject', 'promise']);
  var Q = function (resolver) {
    resolver(qDeferred.resolve, qDeferred.reject);
    return qDeferred.promise;
  };
  Q.defer = jasmine.createSpy('defer').and.returnValue(qDeferred);
  $provide.value('$q', Q);
}));
```

### angular/directive

**测试文件**：`angular/directive/test/at-angular-directive.spec.js`

**测试策略**：分两层测试

1. **指令行为测试**：手动编译 `<h1 mbox>Hello test!</h1>`，验证 getOffer / applyOffer 调用和 mboxDefault 类切换
2. **自动注入测试**：通过 `$rootScope.$broadcast('$viewContentLoaded')` 模拟路由切换，验证元素被自动转换为 mbox 指令

```js
// 模拟 $viewContentLoaded 触发自动注入
setOptionsAndLoadView = function (appendToSelector) {
  options.selector = 'h1';
  if (appendToSelector) {
    options.appendToSelector = true;
  }
  $rootScope.$broadcast('$viewContentLoaded');
};
```

### angular/ng-route

**测试文件**：`angular/ng-route/test/at-angular-ng-route.spec.js`

**Mock 依赖**：`at-angular-ng-route.testutil.js`（提供完整的 Angular 应用配置，含路由定义）

**HTML Fixture**：`test/home.html` 和 `test/blog.html` 作为路由模板

**测试策略**：通过 `$location.path()` 触发路由切换，验证 resolve 阶段获取 offer、viewContentLoaded 阶段应用 offer：

```js
it('should get and apply offer on route change to /', function () {
  $location.path('/');
  $rootScope.$digest();
  expect($route.current.locals.offerData.offer).toEqual('<p>Sample Offer</p>');
  expect(offerService.getOfferPromise).toHaveBeenCalled();
  expect(offerService.applyOfferPromise).toHaveBeenCalled();
});
```

### angular/ui-router

**测试文件**：`angular/ui-router/test/at-angular-ui-router.spec.js`

**测试策略**：与 ng-route 类似，但通过 `$state.go()` 触发状态切换。

### remote-offers

**测试文件**：`remote-offers/test/at-remote-offers.spec.js`

**HTML Fixture**：`test/promo1.html` 和 `test/promo2.html` 作为远程 offer 内容

**特殊点**：这个模块的测试是**真正异步的**——`getRemoteOffers` 内部使用 `nanoajax` 发起 HTTP 请求，测试通过 Karma 的 `/base/test/` 路径加载 fixture 文件：

```js
it('should apply remote offers', function (done) {
  setTimeout(function () {
    expect(document.getElementById('one').innerHTML.trim()).toBe('<h1>Promo 1</h1>');
    expect(document.getElementById('two').children.length).toBe(1);
    done();
  }, 2000);
}, 3000);  // 超时 3 秒
```

### secure-offer

**测试文件**：`secure-offer/test/at-secure-offer.spec.js`

**Mock 依赖**：`at-secure-offer.testutil.js`

**特殊点**：通过全局变量 `testOffer` 注入 Mock 的 offer 响应（而非通过 `adobe.target.getOffer`），测试重点是 HTML 净化逻辑：

```js
it('should remove customCode offers', function () {
  testOffer = '[{"action":"customCode","content":"alert(6)"}]';
  adobe.target.ext.getSecureOffer({
    mbox: 'jsTest',
    success: function (response) { offers = response; }
  });
  expect(offers[0].content).toEqual('');
});
```

### react/component

**测试文件**：`react/component/test/component.spec.js`

**Mock 依赖**：`component.testutil.js`

**测试策略**：使用 `React.addons.TestUtils.renderIntoDocument` 渲染组件，验证 getOffer 和 applyOffer 被调用：

```js
it('should call getOffer and applyOffer', function () {
  element = React.createElement(Target, {'data-mbox': 'myMbox'});
  component = Utils.renderIntoDocument(element);
  expect(adobe.target.getOffer).toHaveBeenCalled();
  expect(adobe.target.applyOffer).toHaveBeenCalled();
});
```

---

## 补充新场景测试模板

### 模板 1：getOffer 失败回退测试

```js
// 适用于：directive, react, angular2 模块
describe('getOffer failure fallback', function () {
  beforeEach(function () {
    // 覆盖 Mock 使 getOffer 调用 error 回调
    spyOn(adobe.target, 'getOffer').and.callFake(function (opts) {
      opts.error(500, 'Internal Server Error');
    });
    spyOn(adobe.target, 'applyOffer');
  });

  it('should remove mboxDefault class on failure', function () {
    // ... 编译/渲染组件 ...
    $rootScope.$digest();
    expect(element.hasClass('mboxDefault')).toBe(false);  // 元素应该显示
    expect(adobe.target.applyOffer).not.toHaveBeenCalled();
  });
});
```

### 模板 2：快速路由切换竞态测试

```js
// 适用于：ng-route, ui-router 模块
describe('rapid route switching', function () {
  it('should apply the offer for the final route, not the intermediate one', function () {
    var callOrder = [];

    spyOn(offerService, 'getOfferPromise').and.callFake(function (opts) {
      var deferred = $q.defer();
      callOrder.push(opts.mbox);
      // 模拟异步延迟
      setTimeout(function () {
        deferred.resolve({ mbox: opts.mbox, offer: '<p>Offer for ' + opts.mbox + '</p>' });
      }, callOrder.length * 100);  // 第二次调用比第一次延迟更长
      return deferred.promise;
    });

    $location.path('/first');
    $rootScope.$digest();
    $location.path('/second');
    $rootScope.$digest();

    // 验证最终显示的是 /second 的 offer
    expect($route.current.locals.offerData.mbox).toBe('second-route-mbox');
  });
});
```

### 模板 3：React props 变化测试

```js
// 适用于：react/component 模块
describe('componentWillReceiveProps', function () {
  it('should re-fetch offer when mbox prop changes', function () {
    var component = Utils.renderIntoDocument(
      React.createElement(Target, {'data-mbox': 'mboxA'})
    );
    expect(adobe.target.getOffer).toHaveBeenCalledTimes(1);

    // 模拟 props 变化
    component.componentWillReceiveProps({'data-mbox': 'mboxB', 'data-timeout': '3000'});
    expect(adobe.target.getOffer).toHaveBeenCalledTimes(2);
  });

  it('should NOT re-fetch when props are unchanged', function () {
    var component = Utils.renderIntoDocument(
      React.createElement(Target, {'data-mbox': 'mboxA', 'data-timeout': '3000'})
    );
    expect(adobe.target.getOffer).toHaveBeenCalledTimes(1);

    component.componentWillReceiveProps({'data-mbox': 'mboxA', 'data-timeout': '3000'});
    expect(adobe.target.getOffer).toHaveBeenCalledTimes(1);  // 没变，不重新请求
  });
});
```

### 模板 4：MutationObserver 超时测试

```js
// 适用于：remote-offers 模块
describe('MutationObserver timeout', function () {
  it('should unhide elements after 30s timeout when selector never appears', function (done) {
    // 注入一个不匹配任何 DOM 元素的 offer
    adobe.target.ext.getRemoteOffers([{
      url: '/base/test/promo1.html',
      selector: '#nonexistent-element'
    }]);

    // 等待 30 秒（测试中可缩短超时参数或 mock setTimeout）
    setTimeout(function () {
      var headStyles = document.querySelectorAll('head style');
      var hasHiddenStyle = false;
      headStyles.forEach(function (s) {
        if (s.textContent.indexOf('visibility:hidden') > -1) {
          hasHiddenStyle = true;
        }
      });
      expect(hasHiddenStyle).toBe(false);  // 隐藏样式应已被移除
      done();
    }, 31000);
  }, 35000);
});
```

### 模板 5：directive 重复注入防护测试

```js
// 适用于：angular/directive 模块
describe('duplicate injection prevention', function () {
  it('should not inject mbox directive twice for the same mbox', function () {
    options.selector = 'h1';
    var h1 = angular.element('<h1>Test</h1>');
    angular.element(document.body).append(h1);

    // 第一次触发
    $rootScope.$broadcast('$viewContentLoaded');
    expect(h1[0].attributes.mbox).toBeDefined();

    // 第二次触发（应该跳过，因为 #myMbox-dir 已存在）
    $rootScope.$broadcast('$viewContentLoaded');
    // 验证没有创建第二个 mbox 元素
    expect(document.querySelectorAll('#myMbox-dir').length).toBe(1);

    h1.remove();
  });
});
```

---

## 运行测试

### 前置条件

```bash
# 进入具体模块目录
cd angular/ng-route  # 或其他模块

# 安装依赖
npm install
```

### 执行命令

```bash
# 单次运行
npm test

# 或通过 gulp
gulp test

# 带浏览器调试（如果 karma.conf.js 配置了 Chrome launcher）
karma start karma.conf.js --browsers Chrome --single-run=false
```

### Karma 配置要点

各模块的 `karma.conf.js` 通常包含：

```js
files: [
  // 1. 依赖库（Angular, jQuery 等）
  'node_modules/angular/angular.js',
  'node_modules/angular-route/angular-route.js',
  'node_modules/angular-mocks/angular-mocks.js',

  // 2. Mock 基础设施（必须在源码之前加载）
  'test/*.testutil.js',

  // 3. 扩展源码
  'src/*.js',

  // 4. HTML 模板（通过 karma-ng-html2js-preprocessor 转换）
  'test/*.html',

  // 5. 测试用例（最后加载）
  'test/*.spec.js'
]
```

**加载顺序很重要**：`testutil.js` 必须在源码之前加载，因为源码中的 `registerExtension` 调用依赖 `testutil.js` 中定义的 `adobe` 全局变量。

### 添加新的测试 fixture

1. 在 `test/` 目录下创建 HTML 文件
2. 在 `karma.conf.js` 的 `files` 数组中添加
3. 如果使用 Angular 模板，确保 `karma-ng-html2js-preprocessor` 配置了对应的模板路径
