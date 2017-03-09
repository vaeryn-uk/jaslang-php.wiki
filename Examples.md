# Examples
Listed are some simple examples demonstrating the language features available in Jaslang.

_The language may change considerably as it is being developed, so these examples may not accurately reflect the syntax at present._

These examples can also be found in [the examples directory](https://github.com/ehimen/jaslang/tree/master/examples/jaslang).

## Numbers, functions and operators
```
sum(1, 3)                               // "4"
subtract(-4.5, -3)                      // "-1.5"
1 + 3 + 2 + 5 - 2                       // "9"
```

## Booleans & strings
```
"ello" == substring("hello", 1, 4)     // "true"
```

## Syntax checking
```
sum(1, sum(2, sum(3, 4))                // "Jaslang syntax error! Input: sum(1, sum(2, sum(3, 4))
                                        //  Unexpected end of input"
foo bar                                 // "Jaslang syntax error! Input: foo bar 
                                        //  Unexpected token: bar @5"
```

## Type validation & stack traces
```
random(sum(1, random("hello world")))   // Jaslang runtime exception! Invalid argument at position 0. Expected "number", got hello world
                                        // #0 > random(sum(1, random("hello world")))
                                        // #1 > sum(1, random("hello world"))
                                        // #2 > random("hello world")
```

## Variables
```
let pi : number = 3.142;
let radius : number = 5;

2 * pi * radius                         // 31.42
```

## Type safety
```
let foo : number = "bar"                  // Jaslang runtime exception! Assignment expected value of type number, but got "bar"
                                             #0 > let foo : number = "bar"
```

## Conditionals & loops
```
let n : number = 4;
let total : number = 0;

while (!(n == 0)) {
    if (total == 0) {
        total = 1;
    }

    if (!(total == 0)) {
        total = (total * n);
    }

    n = (n - 1);
}

total                                   // 24
```

## User-defined functions (known as lambdas)
```
let printit : lambda = (what : string) => {
    print(what)
}

let callit : lambda = (fn : lambda, with : string) => {
    fn(with)
}

callit(printit, 'hello world')          // 'hello world'
```