Welcome to the zicko wiki!

## rough idea of grammer

```
var s1 string
var i1 int 
var s2 string[]
var i2 int[]
var m map(string, any)

var s3 // string if type is omit

print(s)
println(s)

if expr {
    statement | expr
}

for ... {

}

match expr {
    expr -> statement | expr
    ... 
}

var a, b = expr, expr

const c = expr

func identifier (type*) type, ... {
    statement | expr
    ...
    return expr*
}
```

## examples

```
# multiple lines

echo 'hello world from bash!'

#zicko
func test(s string) int {
  print(s)
  return 0
}

var s = 'hello world from zicko!'
var i = test(s)
print(i)
#done
```
```
# single lines

echo 'hello world from bash!'

#z print("hello world from zicko!")
```

## usage

* `$ zicko source.zi`
  * compile and execute

* `$ zicko --pure source.zi`
  * compile and execute but expect pure zicko syntax source

* `$ zicko --build source.zi`
  * compile and output bash-formed script to stdout