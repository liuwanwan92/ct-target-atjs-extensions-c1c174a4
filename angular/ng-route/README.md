# at-angular-ng-route
> Angular ngRoute Adobe Target **at.js** extension  
> This adds a Target getOffer() resolve to all ngRoute routes and applies the resolved offer once a view is loaded.

## Overview

This extension applies a Target getOffer() promise resolve to all of your app's ngRoute routes. Thus, when a route is selected, the requested Target offers are fetched via **at.js** API.  
Once the view corresponding to the current route is fully loaded, the offer is applied to the elements matching the configured Target selector (provided in options parameter).  
The extension should be used in Angular apps utilizing the ngRoute routing module (`angular-route(.min).js`).  
The extension has been tested with Angular v1.5.8. Older Angular versions may not be fully supported.  
**Note:** The extension requires [`at-angular-common extension`](../common/)(`target.angular.common` Angular module). If you're not already loading it separately in your app, just use the `at-angular-ng-route+common.js` version, which has it bundled.

## Usage

```javascript
adobe.target.ext.angular.initRoutes(app, options);
```

where `options` object contains custom **at.js** options.  

## Options

> The following options can be provided in the `options` object:

Key | Type | Mandatory | Description
--- | ---- | --------- | -----------
`mbox` | String | Yes | mbox name. It is mandatory if you want to track clicks. If not provided, an error will be logged and tracking event won't be attached.
`params` | Object | No | mbox parameters - an object of key-value pairs, that has the following structure:<br>`{`<br>`"param1": "value1",`<br>`"param2": "value2"`<br>`}`
`timeout` | Number | No | timeout in milliseconds. If not specified, default adobe.target will be used. Default timeout is the one set via mbox.js settings. This value can be configured using mbox.js settings in Target Classic Admin UI Advanced Mode or in Bullseye UI.
`element` | DOM element | No | Dom element to be used as container for the target offer content. This option excludes the usage of `selector` option. If both are specified, an error will be logged and applyOffer() execution will be cancelled.
`selector` | String | No | CSS selector used to identify the HTML element that shall contain the offer content. If selector is not provided, it shall be assumed that the HTML element to be used is HTML HEAD, or document.documentElement, in case HTML HEAD is not present. This option excludes the usage of `element` option. If both are specified, an error will be logged and applyOffer() execution will be cancelled.

## SPA Lifecycle

This extension is designed for **one-time initialization**. Call `initRoutes` once during app startup (typically in a `<script>` tag or `app.run` block). Do NOT call it inside route change handlers.

### Timing

```
Route change start → resolve phase: getOfferPromise() fetches offer
                   → View loads → $viewContentLoaded: applyOfferPromise() applies offer
```

The offer data is bound to `$route.current.locals.offerData`, ensuring that `$viewContentLoaded` always applies the offer belonging to the **current** route — not a stale one from a previous navigation. This makes the extension safe against rapid route switching.

### Route Filtering

Use `allowedRoutesFilter` and `disallowedRoutesFilter` in options to control which routes trigger Target calls. Both filters match against the route path string (e.g., `/blog`, `/products`).

### Known Limitations

- There is no `destroy()` / `teardown()` API. The `$rootScope.$on('$viewContentLoaded', ...)` listener persists for the app's lifetime.
- The underlying `at.getOffer()` call is not cancelled if the user navigates away before it completes. The resolve pattern prevents stale offers from being applied, but the network request still completes.

### Anti-patterns

```js
// WRONG: re-initializing on every route change
$rootScope.$on('$routeChangeSuccess', function() {
  adobe.target.ext.angular.initRoutes('myApp', opts);  // creates duplicate listeners!
});

// CORRECT: initialize once at startup
adobe.target.ext.angular.initRoutes('myApp', opts);
```

## Related Documentation

- [SPA Integration Guide](../../docs/SPA_INTEGRATION_GUIDE.md) — full guide covering all frameworks
- [Testing Guide](../../docs/TESTING_GUIDE.md) — test patterns and templates
- Demo: [`demos/examples/angular/route_change_demo.html`](../../demos/examples/angular/route_change_demo.html)

## License

Apache-2.0 © [Adobe Systems, Inc.](http://www.adobe.com)
