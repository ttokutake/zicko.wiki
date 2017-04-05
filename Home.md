Welcome to the zicko wiki!

## rough idea of grammer

```
var s string
var i int 
var s string[]
var i int[]
var m map(string, any)

var s // string if type is omit

print(s)
println(s)

if expr {
    statement | expr
}

for(...) {

}

match expr {
    expr -> statement | expr
    ... 
}

var a, b = expr, expr

const a = expr

func identifier (type*) type, ... {
    statement | expr
    ...
    return expr*
}
```