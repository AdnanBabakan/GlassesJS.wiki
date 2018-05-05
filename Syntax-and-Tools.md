# Syntax
Almost SJS codes are based on JavaScript syntax but there are some new features that SJS makes you move faster.

## Flagging functions
Using this new syntax you can define what the function's returning value will be by the type.

Example:
```html
<script run>
    function test():string {
        return 6+6;
    }
</script>
```
The function ```test()``` will return number 12 as an string which can't be included in mathematical performances.
```html
<script run>
    function test():string {
        return 6+6;
    }
    echo(test() + 4);
</script>
```
So the code below will show number 124 and not 16.

Flags are listed below:

Row | Flag | Description
--- | ---- | -----------
1 | ```string``` / ```str``` | Will return the value as an string type.
2 | ```number``` / ```int``` | Will return the value as an int type.
3 | ```boolean``` | Will return the value as a boolean type.
4 | ```undefined``` / ```null``` | Will return undefined and the function won't have any returning value.

If you define a wrong flag the return value's type will be the same as if native JavaScript evaluated it.

## Leveling functions
This feature is inspired by Hacklang of Facebook.

I call this feature leveling function which will help you chain your functions using a simple way.

Assume the code below:
```html
<script run>
    function sum(a, b) {
        return a+b;
    }
    echo(sum(sum(2,3),sum(2,3)));
</script>
```
It's complicated, isn't it?

I made it much simpler by adding a new syntax like below:
```html
<script run>
    function sum(a, b) {
        return a+b;
    }
    | sum(3, 2) > sum($$, $$) > echo($$) |
</script>
```
Simply start with a pipe ```|``` and finish with the same. Between them you can add as much function as you need and level them by ```>``` sign. ```$$``` sign will be replaced wit the previous functions value. This code will be the same as the upper code.