[Pattern](https://github.com/essentialib/pattern) is a JavaScript library that provides a builder to construct regular expressions.

---

Here's how to implement `/-?(\d+)/` as a `Pattern`.
```js
// same as /-?(\d+)/
const isInteger = Pattern(_ => _
    .maybe('-')  
    .capture(g1 => g1
        .digit().oneOrMore()
    )
);
```
See the [Rules](https://github.com/essentialib/pattern/wiki/Rules) page for more syntax.
  
The Pattern function returns a `PatternEx` type.  
Since `PatternEx` inherits from `RegExp`, all prototype functions of `RegExp` can be used as is. 
<details>
  <summary>Few exceptions</summary> 

- `String.replace(RegExp, String)` -> `PatternEx.replace(String, String)`
- `String.match(RegExp)` -> `PatternEx.match(String)`

</details>

```js
console.log(isInteger.test('-234'));    // true
console.log(isInteger.match('where is integer 1234 where'));
console.log(isInteger.replace('where is integer 1234 where', 'integer'));    // where is integer integer where
```