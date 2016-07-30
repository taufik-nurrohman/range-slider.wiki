### Code

~~~ .javascript
// RSM: range slider multiple
function RSM(target, event, vertical) {
    for (var i = 0, len = target.length; i < len; ++i) {
        RS(target[i], event, vertical);
    }
    return target;
}
~~~

### Usage

~~~ .javascript
var slider = RSM(document.querySelectorAll('.slider'), function(value) {
    document.querySelector('#result').innerHTML = value + '%';
});
~~~

### Demo

 - https://jsfiddle.net/tovic/jbt6asvw