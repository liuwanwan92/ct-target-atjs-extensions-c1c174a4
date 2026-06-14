# at-secure-offer
> An Adobe Target **at.js** extension that sanitizes fetched Target offers

## Overview

This extension makes use of [Google Caja JsHtmlSanitizer](https://github.com/google/caja/wiki/JsHtmlSanitizer) to sanitize offers fetched via **at.js** `getOffer()` calls.

## Syntax

```javascript
adobe.target.ext.getSecureOffer(options);
```

## Options

> The `options` parameter specification is the same as for **at.js** `getOffer()`.

Key | Type | Mandatory | Description
--- | ---- | --------- | -----------
`mbox` | String | Yes | mbox name. It is mandatory if you want to track clicks. If not provided, an error will be logged and tracking event won't be attached.
`params` | Object | No | mbox parameters - an object of key-value pairs, that has the following structure:<br>`{`<br>`"param1": "value1",`<br>`"param2": "value2"`<br>`}`
`timeout` | Number | No | timeout in milliseconds. If not specified, default adobe.target will be used. Default timeout is the one set via mbox.js settings. This value can be configured using mbox.js settings in Target Classic Admin UI Advanced Mode or in Bullseye UI.
`success` | Function | Yes | Callback to be executed when a response is received from the server. The success callback function will receive a single parameter that represents an array of offer objects.
`error` | Function | Yes | Callback to be executed when an error occurs.

## SPA Lifecycle

### Usage in SPA Context

`getSecureOffer` is a low-level API that wraps `at.getOffer()` with HTML sanitization. In a SPA, you are responsible for:

1. **Calling it at the right time** — typically in a route resolve or component lifecycle hook
2. **Applying the sanitized offer** — the `success` callback receives the sanitized offer; you must call `at.applyOffer()` yourself
3. **Handling failures** — the `error` callback must handle cleanup (e.g., unhiding elements)

### Failure Behavior

Unlike `getRemoteOffers`, this extension does **not** automatically manage element visibility. You must handle the `mboxDefault` class (or equivalent flicker prevention) yourself in both `success` and `error` callbacks.

### Anti-patterns

```js
// WRONG: calling getSecureOffer without managing element visibility
adobe.target.ext.getSecureOffer({
  mbox: 'myMbox',
  success: function(response) {
    at.applyOffer(response);  // element shown with offer
  }
  // no error handler — if getOffer fails, element stays hidden forever!
});

// CORRECT: always handle both paths
adobe.target.ext.getSecureOffer({
  mbox: 'myMbox',
  success: function(response) {
    at.applyOffer(response);
    document.querySelector('#myEl').classList.remove('mboxDefault');
  },
  error: function(status, error) {
    console.error('getSecureOffer failed:', error);
    document.querySelector('#myEl').classList.remove('mboxDefault');
  }
});
```

## Related Documentation

- [SPA Integration Guide](../docs/SPA_INTEGRATION_GUIDE.md) — full guide covering all frameworks
- [Testing Guide](../docs/TESTING_GUIDE.md) — test patterns and templates

## License

Apache-2.0 © [Adobe Systems, Inc.](http://www.adobe.com)
