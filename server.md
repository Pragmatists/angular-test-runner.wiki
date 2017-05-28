In contrast to `stubbing` http requests using [$httpBackend](https://docs.angularjs.org/api/ngMock/service/$httpBackend) `angular-test-runner` allows to `fake` http request to server. It uses [Sinon JS](http://sinonjs.org/) internally. Thanks to that we can test real http comunication inside our tests wthout flushing anything since we have our local fake server.

## Initialization

### test.http([[config](http://sinonjs.org/releases/v1.17.7/fake-xhr-and-server/#fake-server)])

```typescript
var test = require('angular-test-runner');

const server = test.http();
```

# Methods

## get(url, handler)

### Parameters
| Argument      | Type               | Description  |
| ------------- |:-------------:| -----:|
| url      | string, RegExp          | url or regexp to match http requests |
| handler  | function(IHttpHandler)  |   function which will be call after matching http request |




