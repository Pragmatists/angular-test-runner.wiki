## click[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Click html element.

```typescript
var click = testRunner.actions.click;
```
### Example
```typescript
it('click test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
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
    var html = app.runHtml('<some-html></some-html>');
    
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

## type(text)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Type some text into input field.

```typescript
var type = testRunner.actions.type;
```

### Example

```typescript
it('type test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        type('Some text').in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## keypress(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Press key.

```typescript
var keypress = testRunner.actions.keypress;
```

### Example

```typescript
it('keypress test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        keypress(13).in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## keyup(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Press key.

```typescript
var keyup = testRunner.actions.keyup;
```

### Example

```typescript
it('keypress test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        keyup(13).in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## keydown(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Press key.

```typescript
var keydown = testRunner.actions.keydown;
```

### Example

```typescript
it('keypress test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        keydown(13).in('.my-element')
    );
    
    html.verify(
        // assertions    
    )
});
```
## mouseover(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Put mouse over element.

```typescript
var mouseover = testRunner.actions.mouseover;
```

### Example

```typescript
it('keypress test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        mouseover(13).in('.my-element')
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
## mouseleave(key)[.[in](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/in)(cssSelector)][.[after](https://github.com/Pragmatists/angular-test-runner/wiki/Operators/after)(timeout)]

Leave mouse from element.

```typescript
var mouseleave = testRunner.actions.mouseleave;
```

### Example

```typescript
it('keypress test', () => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        mouseleave(13).in('.my-element')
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