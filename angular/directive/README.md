# at-angular-directive
> Angular Directive Adobe Target **at.js** extension  
> This provides the `mbox` Angular directive, and also allows for its automatic applying/appending to elements matched by a given CSS selector.

## Overview

This extension adds a `mbox` **directive** provider to your Angular module, which fetches and applies Target offers via **at.js** API, based on provided options.  
Additionally, in case a CSS selector is provided in `selector` options property, `mbox` directive will be automatically set in matched elements' attributes (unless `appendToSelector: true` property is also set, in which case it will instead be appended as a separate `<div>` after each element).  
DOM elements matching the directive will remain hidden, until the offers are applied (or an error occures when fetching/applying them).  
The extension has been tested with Angular v1.5.8. Older Angular versions may not be fully supported.    
**Note:** The extension requires [`at-angular-common extension`](../common/)(`target.angular.common` Angular module). If you're not already loading it separately in your app, just use the `at-angular-directive+common.js` version, which has it bundled.

## Usage

```javascript
adobe.target.ext.angular.initDirective(app, options);
```

where `options` object contains custom **at.js** options.  

## Options

> The following options can be provided in the `options` object:

Key | Type | Mandatory | Description
--- | ---- | --------- | -----------
`mbox` | String | Yes | mbox name. It is mandatory if you want to track clicks. If not provided, an error will be logged and tracking event won't be attached.
`params` | Object | No | mbox parameters - an object of key-value pairs, that has the following structure:<br>`{`<br>`"param1": "value1",`<br>`"param2": "value2"`<br>`}`
`timeout` | Number | No | timeout in milliseconds. If not specified, default adobe.target will be used. Default timeout is the one set via mbox.js settings. This value can be configured using mbox.js settings in Target Classic Admin UI Advanced Mode or in Bullseye UI.
`selector` | String | No | If provided, the extension will attempt to set `mbox` directive in the attributes of elements matched by the selector
`appendToSelector` | Boolean | No | Used together with `selector` option. If true, appends `mbox` directive as a separate `<div>` after each matched element, instead of setting it in element attributes

## Notes and known issues

* **Note:** in case a `selector` is provided with `appendToSelector: false`, the extension will overwrite the `id` attribute of the matched elements;
* In some Angular apps using partial views, the auto-setting of `mbox` directives based on a provided selector may not function.  
This may happen due to the DOM elements to be matched by the selector being unavailable at the moment of `$viewContentLoaded` hook execution.  
A proper (flicker-less) fix for this may be provided in a future version.

## SPA Lifecycle

This extension is designed for **one-time initialization**. Call `initDirective` once during app startup.

### Timing

```
$viewContentLoaded fires
    → Check isMboxInjectionAllowed:
        1. Route is allowed? (routeService)
        2. mbox element not already in DOM? (#mboxId check)  ← prevents duplicates
        3. Target selector element exists?
    → $compile mbox directive onto target element
    → pre-link: addClass('mboxDefault')  → element hidden
    → post-link: getOfferPromise → applyOfferPromise
    → finally: removeClass('mboxDefault') → element shown (success or failure)
```

### Duplicate Injection Prevention

The directive includes a built-in guard (`isMboxInjectionAllowed`) that checks whether a DOM element with the mbox ID already exists. This prevents duplicate injections when `$viewContentLoaded` fires multiple times (e.g., on route changes where the target element persists across views).

However, if the target element is **removed and re-added** (e.g., via `ng-if` or component unmount/remount), the guard will pass again and a new mbox directive will be compiled — triggering a fresh `getOffer` call. This is expected behavior.

### Known Limitations

- There is no `destroy()` / `teardown()` API.
- If `$viewContentLoaded` fires before the target DOM element is rendered (common with lazy-loaded components), the injection will silently fail with no retry mechanism.
- `appendToSelector: false` overwrites the target element's `id` attribute.

### Failure Behavior

On `getOffer` or `applyOffer` failure, the `.finally` block removes the `mboxDefault` class, making the element visible with its default content. The element will not remain hidden.

### Anti-patterns

```html
<!-- WRONG: mixing directive auto-injection with getRemoteOffers on same element -->
<div id="promo" mbox data-mboxname="myMbox"></div>
<script>
  adobe.target.ext.getRemoteOffers([{ url: '/promo.html', selector: '#promo' }]);
</script>

<!-- CORRECT: use one mechanism per element -->
<div id="promo" mbox data-mboxname="myMbox"></div>
<div id="remote-slot"></div>
<script>
  adobe.target.ext.getRemoteOffers([{ url: '/promo.html', selector: '#remote-slot' }]);
</script>
```

## Related Documentation

- [SPA Integration Guide](../../docs/SPA_INTEGRATION_GUIDE.md) — full guide covering all frameworks
- [Testing Guide](../../docs/TESTING_GUIDE.md) — test patterns and templates
- Demo: [`demos/examples/angular/directive_example.html`](../../demos/examples/angular/directive_example.html)

## License

Apache-2.0 © [Adobe Systems, Inc.](http://www.adobe.com)
