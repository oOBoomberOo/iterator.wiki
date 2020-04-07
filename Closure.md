# About

Some iterator need to run a function to determine the state of the result (i.e. `sum`, `any`, `map`), function like this is called "Closure" and you need special setup for closure.

## Register Closure
You must register a closure to be able to call them.
Before register a closure you must have a "namespace" and "id" prepare for this closure first.
In this example we'll use namespace: `wiki::closure` and id: `42`
1. create a "registry_function". This function will only let closure call with the namespace `wiki::closure` to run.
```mcfunction
execute if data storage boomber:iterator/function function{namespace: "wiki::closure"} run function <function_list>
```

2. register the "registry_function" by adding it to a function tags at `/data/boomber/tags/functionsiterator/function_registry.json`
```json
{
    "values": {
        "<registry_function>"
    }
}
```

3. create a "function_list" function. This function will determine the closure id and call them accordingly
```mcfunction
execute if score $function.id ffi.iter matches 42 run function <example_closure>
```

4. create an "<example_closure>". This is your closure that you will be able to call.
```mcfunction
say hello, world!
```

5. calling a closure. At line #3 you will notice `{ namespace: "wiki::closure", id: 42 }`, this is the syntax for referencing a closure to iterator.
In this case, `for_each` is an iterator that takes a closure and runs it *for each* element.
```mcfunction
data modify storage boomber:iterator input set value [1, 2, 3, 4, 5]
function boomber:iterator/new

data modify storage boomber:iterator input set value { namespace: "wiki::closure", id: 42 }
function boomber:iterator/for_each
function boomber:iterator/compute
```
If done correctly, this should print "hello, world!" 5 times.

## Usage
We'll use `map` iterator as an example of closure.
```mcfunction
data modify storage boomber:iterator input set value [1, 2, 3, 4, 5]
function boomber:iterator/new

data modify storage boomber:iterator input set value { namespace: "wiki::closure", id: 1 }
function boomber:iterator/map

function boomber:iterator/collect
function boomber:iterator/compute
```
And this is the function `id=1`
```mcfunction
execute store result storage boomber:iterator/function return int 2 run data get storage boomber:iterator/function item
```

## Parameter
Closure is a function that runs independent of entity and location so these parameters are used to replace those instead.

### `$function.id` (read-only)
This is scoreboard that contains closure's id that you can use to determine the function to run in the function registry process.

### `boomber:iterator/function` (read, write)
This is a data storage that allow you to read and manipulate the iterator.
```
{
    function: closure's calling syntax,
    item: current item of iterator,
    compute: sandbox storage that you can use to store temporary value,
    return: the returned item after calling this closure, use this to modify iterator
}
```

## Passing extra parameter
You can include more parameter inside closure's calling syntax to pass your own function parameter to closure.
```mcfunction
data modify storage boomber:iterator input set value ["megumin", "kazuma", "darkness", "aqua"]
function boomber:iterator/new

data modify storage boomber:iterator input set value { namespace: "std::iterator", id: 1, keyword: "yunyun" }
function boomber:iterator/any
function boomber:iterator/compute
```
`{ namespace: "std::iterator", id: 1 }` is a provided function which test for equality between iterator's items and the given keyword and `boomber:iterator/any` check whether there is element that will make the given closure return `true`