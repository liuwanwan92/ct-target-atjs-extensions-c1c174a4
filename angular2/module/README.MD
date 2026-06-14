# target-ng-module

## Installation

To install this library, run:

```bash
$ npm install @adobe/target-ng-module --save
```

## Consuming Target library module

Install the library and then from your Angular `AppModule`:

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';

// Import the library
import { TargetModule } from '@adobe/target-ng-module';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,

    // Specify Target library as an import
    TargetModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

Once the library is imported, you can use Target **mbox** directive in your Angular application:

```javascript
// Specify Target options in your app.component.ts
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html'
})
export class AppComponent {
  targetOpts = {
    mbox: 'simpleDirective'
  };
}
```

```xml
<!-- You can now use Target mbox directive in app.component.html -->
<h1>
  {{title}}
</h1>
<div [mbox]="targetOpts">
  Default content
</div>
```

## Options

> The following Target options can be set on the **mbox** directive:

Key | Type | Mandatory | Description
--- | ---- | --------- | -----------
`mbox` | String | Yes | mbox name. It is mandatory if you want to track clicks. If not provided, an error will be logged and tracking event won't be attached.
`params` | Object | No | mbox parameters - an object of key-value pairs.
`timeout` | Number | No | timeout in milliseconds. If not specified, default adobe.target will be used.

## Development

To generate all `*.js`, `*.d.ts` and `*.metadata.json` files:

```bash
$ npm run build
```

To lint all `*.ts` files:

```bash
$ npm run lint
```

To publish built package, login to NPM and then publish with:
```bash
$ npm publish dist
```

## SPA Lifecycle

### Timing

```
Component with [mbox] created
    → @Input setter fires: addMboxClass(el) → element hidden
    → TargetService.getOffer(opts) → Promise
    → TargetService.applyOffer(offer) → DOM updated
    → removeMboxClass(el) → element shown
    → On error: console.error + removeMboxClass → element shown with default content
```

### Re-triggering on Input Changes

The `[mbox]` directive uses an `@Input` setter, which fires **every time the bound value changes**. If the parent component re-renders and passes a new options object, a fresh `getOffer → applyOffer` cycle is triggered. This is the primary mechanism for responding to route changes or dynamic mbox configurations.

### Race Condition Warning

**There is no request cancellation or deduplication.** If the `[mbox]` input changes rapidly (e.g., during quick route transitions), multiple `getOffer` calls will be in-flight simultaneously. The last one to complete will overwrite the DOM, which may be a stale result from an earlier navigation.

To mitigate this, consider:
1. Using a stable mbox name per route and Angular's route guards
2. Debouncing changes to the `[mbox]` input in the parent component
3. Checking if the element is still in the current route's view before applying the offer

### Component Destroy

There is no `ngOnDestroy` cleanup in the directive. If the host component is destroyed while `getOffer` is in-flight, the callback may attempt to manipulate a removed DOM element.

### Recommendations

```typescript
// GOOD: stable reference prevents unnecessary re-triggers
targetOpts = { mbox: 'page-mbox', timeout: 3000 };

// BAD: creating a new object literal in template triggers on every change detection
// <div [mbox]="{ mbox: 'page-mbox', timeout: 3000 }"> ← new object every render!
```

## Related Documentation

- [SPA Integration Guide](../../docs/SPA_INTEGRATION_GUIDE.md) — full guide covering all frameworks
- [Testing Guide](../../docs/TESTING_GUIDE.md) — test patterns and templates
- Demo: [`demos/examples/angular2/directive/`](../../demos/examples/angular2/directive/)

## License

Apache-2.0 © [Adobe Systems Inc.](mailto:anischev@adobe.com)
