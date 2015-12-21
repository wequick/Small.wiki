### Web compatible API

* alert

  ```javascript
  alert('message');
  ```
* confirm

  ```javascript
  var b = confirm('message')
  alert(b);
  ```
* open page

  ```html
  <a href="http://www.wequick.net">wequick</a>
  ```
* close page

  ```javascript
  window.close();
  ```

### Native bridge API

```javascript
Small.invoke(method, parameters, callback);
```

#### Internal bridge API

* alert

  ```javascript
  Small.invoke('alert', {
    title: 'title',
    message: 'message', 
    ok: 'OK'
  });
  ```
* confirm

  ```javascript
  Small.invoke('confirm', {
    title: 'title',
    message: 'message', 
    buttons: ['OK', 'Cancel']
  }, function(i) {
    alert('Clicked button at index: ' + i);
  });
  ```
* toast

  ```javascript
  Small.invoke('toast', {
    message: 'message',
    delay: 1 // unit: second, support 1 or 3, default as 1.
  });
  ```
* hud

  ```javascript
  Small.invoke('hud', {
    action: 'show',
    message: 'message'
  });

  Small.invoke('hud', {
    action: 'hide',
    delay: 1 // unit: second, support 1 or 3, default as 1.
  });
  ```

#### Custom bridge API

* Android

  ```java
  Small.setWebViewClient(new WebView.Client() {
      //...
      @Override
      public void onJSInvoked(Context context, WebView view, 
              String method, HashMap<String, Object> parameters, 
              WebView.JsResult result) {
          if (method.equals('some_method')) {
              Object ret = doSomeStuff(parameters);
              result.finish(ret);
          }
      }
  });
  ```
* iOS

  ```objective-c
  [Small registerJSMethod:@"some_method"
              withHandler:^(NSDictionary *parameters, JSValue *callback) {
      id ret = doSomeStuff(parameters);
      [callback callWithArguments:@[ret]];
  }
  ```