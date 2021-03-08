### Character restrictions
* [Only ()+[]!](http://www.jsfuck.com/)  
* [Only +[]{}!$\`](https://portswigger.net/research/executing-non-alphanumeric-javascript-without-parenthesis)

### Leaks
A function's `.toString()` renders its full source code, _including comments_!
```js
function a() {
    /* Top sneaky: flag{1234} */
}
console.log(a.toString());
```