# target-atjs-extensions
Adobe Target extensions to at.js -- the new library for Adobe Target.  At the moment these are mostly for supporting Target in Single Page Application environments. 

## Documentation

* [SPA Integration Guide](docs/SPA_INTEGRATION_GUIDE.md): practical guide for integrating extensions into Single Page Applications — covers routing, lifecycle, race conditions, and anti-patterns.
* [Testing Guide](docs/TESTING_GUIDE.md): test architecture, mock patterns, and templates for adding new test scenarios.

## Extensions

| Module | Framework | Entry Point |
|--------|-----------|-------------|
| [angular/ng-route](angular/ng-route/) | AngularJS + ngRoute | `initRoutes(app, opts)` |
| [angular/ui-router](angular/ui-router/) | AngularJS + UI-Router | `initStates(app, opts)` |
| [angular/directive](angular/directive/) | AngularJS (any routing) | `initDirective(app, opts)` |
| [angular2/module](angular2/module/) | Angular 2+ | `TargetModule [mbox]` |
| [react/component](react/component/) | React | `createTargetComponent(React, opts)` |
| [remote-offers](remote-offers/) | Any | `getRemoteOffers([...])` |
| [secure-offer](secure-offer/) | Any | `getSecureOffer(opts)` |

## Demos

Live demos are available at [GitHub Pages](http://adobe-marketing-cloud.github.io/target-atjs-extensions). Source files are in the [`demos/examples/`](demos/examples/) directory:

| Demo | Description |
|------|-------------|
| [Route Change (ngRoute)](demos/examples/angular/route_change_demo.html) | Offer injection on ngRoute route change |
| [State Change (UI-Router)](demos/examples/angular/state_change_demo.html) | Offer injection on UI-Router state change |
| [Directive Auto-Inject](demos/examples/angular/directive_example.html) | Automatic mbox directive injection |
| [Delayed Resolve](demos/examples/angular/route_change_delay_promise_resolve_demo/) | Manual route resolve pattern |
| [Angular 2+ Directive](demos/examples/angular2/directive/) | `[mbox]` directive in Angular 2+ |
| [React Component](demos/examples/react-component/) | `<Target>` component usage |

## Issues

Place send feedback and questions through [Github Issues](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/issues). We will respond as best we can. Please note, these extensions are not supported by Adobe Client Care or Target Engineering.

## License

Apache-2.0 © [Adobe Systems, Inc.](http://www.adobe.com)
