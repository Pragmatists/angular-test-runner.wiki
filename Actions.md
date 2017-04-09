# Actions

## click

Click html element.

```typescript
var click = testRunner.actions.click;
```
### Example

Element can be clicked like this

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

or in async way. In that case we have to use `done` parameter to tell runner that still there are some async operations.

```typescript
it('async click test', done => {
    var html = app.runHtml('<some-html></some-html>');
    
    html.perform(
        click.in('.my-element').after(200)
    );
    
    html.verify(
        // assertions    
        done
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

## type(text)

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

### Throws
In case of css selector belongs to 
* multiple elements
* no element

`type` method will throw Error

## keypress(key)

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