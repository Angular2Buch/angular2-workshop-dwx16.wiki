* Substitute for ROUTER_FAKE_PROVIDERS @angular/router@3.0.0-alpha.7 test workaround
* see https://github.com/angular/vladivostok/issues/45

```js
import { Router, ActivatedRoute } from '@angular/router';
class MockRouter { createUrlTree() {} }
class MockActivatedRoute { }

beforeEachProviders(() => [
  provide(Router, { useClass: MockRouter }),
  provide(ActivatedRoute, { useClass: MockActivatedRoute })
]);
```