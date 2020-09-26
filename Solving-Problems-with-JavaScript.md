# Solving Problems with JavaScript

## Standard built-in objects
* -Infinity/+Infinity - can be useful to initialize a min/max variable  
**Note**: [Number.MIN_VALUE](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MIN_VALUE) is the number closest to 0, not the most negative number, that JavaScript can represent.
* [Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)
    * Math.min / Math.max
* [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
    * new Array(arrayLength) - can be useful if we know how big the array will be, better than starting empty and pushing
    * use as a stack with push() & pop()
    * use as a queue with push() & shift()
* [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)  
API reference: 
    * Map()
    * Map.prototype.size
    * Map.prototype.has(key)
    * Map.prototype.get(key)
    * Map.prototype.set(key, value)
    * Map.prototype.delete(key)
* [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
    * Set()
    * Set.prototype.size
    * Set.prototype.has(value)
    * Set.prototype.add(value)
    * Set.prototype.delete(value)

## Helpful syntax
* Use default values for function arguments
* Write a quick IIFE to do any recursive processing, example:
```
(function dfs(node, depth = 0) {
  if (node != null) {
    dfs(node.left, depth+1);
    dfs(node.right, depth+1);
  }
})(root);
```
