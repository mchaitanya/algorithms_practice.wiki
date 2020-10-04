# Solving Problems with JavaScript

## Standard built-in objects
* -Infinity/+Infinity - can be useful to initialize a min/max variable  
**Note**: [Number.MIN_VALUE](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MIN_VALUE) is the number closest to 0, not the most negative number, that JavaScript can represent.
* [Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)
    * Math.min / Math.max
* [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
    * `new Array(arrayLength)` - can be useful if we know how big the array will be, better than starting empty and pushing
    * use as a stack with push() & pop()
    * use as a queue with push() & shift()
* [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
    * `String.prototype.charCodeAt(index)` // maps a character to its UTF-16 code
    * `String.fromCharCode(number)` // converts UTF-16 code back to character, also note this is a 'class method'
* [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map), API reference: 
    * `Map()`
    * can initialize a map with `Map([['key1', 'value1'], ['key2', 'value2']])`
    * `Map.prototype.size`
    * `Map.prototype.has(key)`
    * `Map.prototype.get(key)`
    * `Map.prototype.set(key, value)`
    * `Map.prototype.delete(key)`
* [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
    * `Set()`
    * can initialize a set with `Set(array)`;
    * `Set.prototype.size`
    * `Set.prototype.has(value)`
    * `Set.prototype.add(value)`
    * `Set.prototype.delete(value)`
* Heap - not available in the language, see discussion here for ideas:
    * [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/discuss/?currentPage=1&orderBy=most_posts&query=&tag=javascript)
    * [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/discuss/?currentPage=1&orderBy=most_posts&query=&tag=javascript)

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
