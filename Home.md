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

## exmaples

```
# multiple lines

#zicko
func test(s string) int {
  print(s)
  return 0
}

var s = 'hello zicko'
var i = test(s)
print(i)
#done
```
```
# single lines

#z print("hello zicko")
```