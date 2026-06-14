# target-react-component
> React Component Adobe Target **at.js** extension  
> This extension returns a React component, to be used as container for content delivered by **at.js**

## Overview

The extension returns a React component, that acts as a container for offers delivered by **at.js**.  
Initially, it renders a hidden `<div>` element, which is later made visible once the offer content is successfully fetched by `adobe.target.getOffer()` and applied by `adobe.target.applyOffer()`.  
The returned React component is to be composed into React apps, e.g.: `<Target />`  
The component is available as a UMD module, to be included into Webpack/Browserify builds.

## Installation

Install with `npm i @adobe/target-react-component`

## Usage

```javascript (ES6)
import createTargetComponent from '@adobe/target-react-component';
const Target = createTargetComponent(React);

...

<Target data-mbox="testMbox">
  Default mbox content
</Target>
```  

## Options

> The following options can be set on the component as `data-` attributes:

Key | Type | Mandatory | Description
--- | ---- | --------- | -----------
`mbox` | String | Yes | mbox name. It is mandatory if you want to track clicks. If not provided, an error will be logged and tracking event won't be attached.
`params` | Object | No | mbox parameters - an object of key-value pairs, that has the following structure:<br>`{`<br>`"param1": "value1",`<br>`"param2": "value2"`<br>`}`
`timeout` | Number | No | timeout in milliseconds. If not specified, default adobe.target will be used. Default timeout is the one set in the at.js settings. This value can be configured using in the Target UI the on Setup->Implementation->at.js Settings page.

## Notes

* **at.js** must be included in the page before the React app using React components
* Server-side rendering is not yet supported, the extension is intended to be used solely on the client-side
* React Component state updating is disabled (once Target has updated component, app can’t update component)
* `params` attributes can be set as follows: `<Target data-mbox="myMbox" data-param1="value1" data-param2="value2" data-timeout="3000"/>`

## SPA Lifecycle

### Timing

```
render() → returns <div class="mboxDefault"> (hidden)
componentDidMount() → reads data-* attributes → getOffers()
    → at.getOffer() → success: at.applyOffer(), remove mboxDefault class (shown)
                    → error: remove mboxDefault class (shown with default content)
```

### Re-fetching on Props Change

`componentWillReceiveProps` checks whether `data-mbox`, `data-timeout`, or `data-*` params have changed (using `lodash.isEqual` for deep comparison). If any option changed, a new `getOffer` call is triggered. If options are unchanged, no re-fetch occurs.

### `shouldComponentUpdate` Returns `false`

Once Target updates the DOM inside the component, React will **never re-render** it. This is intentional — it prevents React's virtual DOM diff from overwriting the personalized content applied by `at.applyOffer()`. This means:

- Changing `children` props after mount will have no visible effect
- The component's DOM is effectively "owned" by Target after `applyOffer`

### Component Unmount / Remount

**There is no `componentWillUnmount` cleanup.** If the component is unmounted while `getOffer` is in-flight, the success/error callback will still execute and attempt to manipulate a DOM node that React has already removed. This may cause errors or have no visible effect.

**When components remount** (e.g., tab switching, conditional rendering), a full new lifecycle runs: `render` → `componentDidMount` → `getOffers`. This is expected but may cause unnecessary network requests if the component is frequently toggled.

### Recommendations for Repeated Mount/Unmount

```jsx
// Prefer keeping component in DOM with CSS visibility over conditional rendering:

// BAD: triggers full lifecycle on every toggle
{isVisible && <Target data-mbox="myMbox">default</Target>}

// BETTER: component stays mounted, avoids re-fetching
<div style={{ display: isVisible ? 'block' : 'none' }}>
  <Target data-mbox="myMbox">default</Target>
</div>
```

### Anti-patterns

```jsx
// WRONG: using the same mbox name for different components simultaneously
<Target data-mbox="shared-mbox">Content A</Target>
<Target data-mbox="shared-mbox">Content B</Target>
// Click tracking will be ambiguous; offers may conflict

// CORRECT: unique mbox names per placement
<Target data-mbox="sidebar-mbox">Content A</Target>
<Target data-mbox="hero-mbox">Content B</Target>
```

## Related Documentation

- [SPA Integration Guide](../../docs/SPA_INTEGRATION_GUIDE.md) — full guide covering all frameworks
- [Testing Guide](../../docs/TESTING_GUIDE.md) — test patterns and templates
- Demo: [`demos/examples/react-component/`](../../demos/examples/react-component/)

## License

Apache-2.0 [Adobe Systems, Inc.](http://www.adobe.com)
