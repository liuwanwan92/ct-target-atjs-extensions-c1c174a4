# at-remote-offers
> Remote Offers Adobe Target **at.js** extension  
> This extension fetches and applies HTML offers hosted on remote hosts of the same domain.

## Overview

This extension is used to deliver one or multiple HTML offers hosted on a remote host of same domain. It provides a "flicker-free" implementation that loads and injects remote HTML code, hosted on the same domain.  
The extension is especially useful for AEM applications, where multiple HTML components can be retrieved onto the page with only one `getRemoteOffers()` call.

## Usage

```javascript
adobe.target.ext.getRemoteOffers(params);
```

where `params` is an array of parameter objects, referring to each remote offer.  

## Params

> The following parameter object attributes can be provided:

Key | Type | Mandatory | Description
--- | ---- | --------- | -----------
`url` | String | Yes | Remote offer URL (must be on the same domain)
`selector` | String | Yes | CSS selector matching the elements used as remote offer containers
`success` | Function | No | Optional success callback, will be called once a remote offer has been successfully applied
`error` | Function | No | Optional error callback, to be called in case the remote offer could not be fetched
`method` | String | No | Method for handling remote offer injection into DOM. Possible values: `append` (default) or `replace`

## Notes

* In case an offer was successfully fetched, but the DOM element matching the offer selector is not yet present in the DOM at that time, the extension will attempt to apply the offer later, once any elements are added to the DOM. This is accomplished by the use of a MutationObserver.

## Example

```javascript
adobe.target.ext.getRemoteOffers([
	{
		url: '/promo1.html',
		selector: '#one',
		success: function () {
			console.log('Offer one delivered');
		},
		error: function () {
			console.log('Unable to fetch offer one');
		},
		method: 'replace'
	},
	{
		url: '/promo2.html',
		selector: '.two p'
	}
]);
```

## SPA Lifecycle

### Timing

```
getRemoteOffers() called
    → For each offer: inject <style>{selector}{visibility:hidden}</style> into <head>
    → nanoajax.ajax() fetches HTML from URL
    → On success:
        - If selector element exists in DOM → applyOffer() immediately, remove <style>
        - If selector element NOT in DOM → start MutationObserver (if not already running)
    → MutationObserver watches document.documentElement for childList/subtree changes
        - When selector element appears → applyOffer(), remove <style>
        - After 30 seconds → disconnect observer, remove all <style> (timeout cleanup)
    → On fetch error: remove <style>, call error callback
```

### SPA Caveats

**No duplicate call protection**: `getRemoteOffers` does not track in-flight requests. Calling it multiple times with the same selector will result in multiple parallel fetches, and the last one to complete will overwrite previous content. In a SPA with route changes, guard against calling `getRemoteOffers` for the same selector more than once.

**MutationObserver persists across "pages"**: In a SPA, the MutationObserver watches the entire `document.documentElement`. If an offer is fetched on "page A" but its selector only appears on "page B", the observer may apply the offer on the wrong page. The 30-second timeout is the only cleanup mechanism.

**No cancellation**: There is no way to cancel an in-flight `getRemoteOffers` call or disconnect the MutationObserver early. If the user navigates away before the offer is applied, the callback may still fire and modify the DOM.

### Failure Behavior

On HTTP error (non-200 status), the extension:
1. Removes the injected `<style>` element (unhides the target container)
2. Calls the `error` callback if provided
3. Logs an error via `logger.error`

The target element will show its default content.

### Anti-patterns

```js
// WRONG: calling getRemoteOffers on every route change without dedup
$rootScope.$on('$routeChangeSuccess', function() {
  adobe.target.ext.getRemoteOffers([{ url: '/promo.html', selector: '#promo' }]);
});

// CORRECT: track which selectors have pending requests
var pending = {};
function loadPromo(selector, url) {
  if (pending[selector]) return;
  pending[selector] = true;
  adobe.target.ext.getRemoteOffers([{
    url: url,
    selector: selector,
    success: function() { delete pending[selector]; },
    error: function() { delete pending[selector]; }
  }]);
}
```

## Related Documentation

- [SPA Integration Guide](../docs/SPA_INTEGRATION_GUIDE.md) — full guide covering all frameworks
- [Testing Guide](../docs/TESTING_GUIDE.md) — test patterns and templates

## License

Apache-2.0 © [Adobe Systems, Inc.](http://www.adobe.com)
