## click[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Click html element.

```typescript
var click = testRunner.actions.click;
```
### Example
```typescript
it('click test', () => {
    var html = app.runHtml('<button class="my-element"></button>');
    
    html.perform(
        click.in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
### Throws
In case of css selector belongs to 
* multiple elements
* no element

`click` method will throw Error

## wait(miliseconds)

Wait for some delay. 

```typescript
var wait = testRunner.actions.wait;
```

### Example

We have to use `done` parameter to tell runner that still there are some async operations.

```typescript
it('async click test with wait', done => {
    var html = app.runHtml('<button class="my-element"></button>');
    
    html.perform(
        click.in('.my-element'),
        wait(200)
    );
    
    html.verify(
        // assertions    
        done
    )
});
```

## type(text)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Type some text into input field.

```typescript
var type = testRunner.actions.type;
```

### Example

```typescript
it('type test', () => {
    var html = app.runHtml('<input class="my-element"></input>');
    
    html.perform(
        type('Some text').in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## keypress(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Press key.

```typescript
var keypress = testRunner.actions.keypress;
```

### Example

```typescript
it('keypress test', () => {
    var html = app.runHtml('<div class="my-element"></div>');
    
    html.perform(
        keypress(13).in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## keyup(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Press key.

```typescript
var keyup = testRunner.actions.keyup;
```

### Example

```typescript
it('keyup test', () => {
    var html = app.runHtml('<div class="my-element"></div>');
    
    html.perform(
        keyup(13).in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## keydown(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Press key.

```typescript
var keydown = testRunner.actions.keydown;
```

### Example

```typescript
it('keydown test', () => {
    var html = app.runHtml('<div class="my-element"></div>');
    
    html.perform(
        keydown(13).in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## mouseover[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Put mouse over element.

```typescript
var mouseover = testRunner.actions.mouseover;
```

### Example

```typescript
it('mouseover test', () => {
    var html = app.runHtml('<div class="my-element"></div>');
    
    html.perform(
        mouseover.in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
### Throws
In case of css selector belongs to 
* multiple elements
* no element

`mouseover` method will throw Error

## mouseleave[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#incssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Leave mouse from element.

```typescript
var mouseleave = testRunner.actions.mouseleave;
```

### Example

```typescript
it('mouseleave test', () => {
    var html = app.runHtml('<div class="my-element"></div>');
    
    html.perform(
        mouseleave.in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
### Throws
In case of css selector belongs to 
* multiple elements
* no element

`mouseleave` method will throw Error

## blur[.[from](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#fromcssselector)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Fires blur event for an element.

```typescript
var blur = testRunner.actions.blur;
```

### Example

```typescript
it('blur test', () => {
    var html = app.runHtml('<input class="my-element">');

    html.perform(
        blur.from('.my-element')
    );

    html.verify(
        // assertions
    )
});
```
### Throws
In case of css selector belongs to
* multiple elements
* no element

`blur` method will throw Error

## navigateTo(url)[.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Testing-DOM-interactions#aftertimeout)(timeout)]

Navigate to url.

```typescript
var navigateTo = testRunner.actions.navigateTo;
```

### Example

```typescript
it('navigateTo action test', () => {
    var html = app.runHtml('<div></div>');
    
    html.perform(
        navigateTo('/user/13/address')
    );
    
    html.verify(
        // assertions    
    )
});
```

## apply(element)

Scope apply on element.

```typescript
var apply = testRunner.actions.apply;
```

### Example

```typescript
it('apply action test', () => {
    var html = app.runHtml('<div></div>');
    
    html.perform(
        apply(/*co tu trzeba wpisać*/)
    );
    
    html.verify(
        // assertions    
    )
});
```

## expectElement(element)

Expect html element to have met some conditions.

```typescript
var expectElement = testRunner.actions.expectElement;
```

### Example

```typescript
it('expectElement action test', () => {
    var html = app.runHtml('<div class="my-element">Some text</div>');
    
    html.perform(
        expectElement('.my-element').toContainText('Some text')
    );
    
    html.verify(
        // assertions    
    )
});
```

## listenTo(event, [handler])

Listen to Angular event.

```typescript
var listenTo = testRunner.actions.listenTo;
```

### Example

```typescript
it('listenTo action test', () => {
    var dataFromEvent;
    var html = app.runHtml('<div></div>');
    
    html.perform(
        listenTo('someEvent', function (data) {
                dataFromEvent = data;
        }),
    );
    
    $rootScope.$emit('someEvent', 'Event data!');
    
    expect(dataFromEvent).toEqual('Event data!');
});
```

## publishEvent(event, data)

Publish Angular event.

```typescript
var publishEvent = testRunner.actions.publishEvent;
```

### Example

```typescript
it('publishEvent test', () => {
    var dataFromEvent;
    var html = app.runHtml('<div></div>');
    html.perform(
        listenTo('someEvent', function (data) {
            dataFromEvent = data;
        }),
    );
    
    html.perform(
          publishEvent('externalGreeting', 'Event data!')
    );
    
    expect(dataFromEvent).toEqual('Event data!');
});
```


# Operators

## in(cssSelector)

Select element to perform action on.

## from(cssSelector)

Select element to perform action on.

## after(timeout)

Perform action after delay.