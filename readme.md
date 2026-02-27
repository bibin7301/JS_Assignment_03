
## Assignment 03
## Operators
## 1.	Guess the output

## a. console.log(10 + "5");
```
// 105
```
## b. console.log("10" - 5);
```
// 5
```

## c. console.log(2 + 3 * 4);
```
// 14
```
## d. let x = 5;
## x += 3;
## console.log(x);
```
// 8
```

## e. console.log(5 == "5");
## console.log(5 === "5");
```
//  True
    False

```
## f. console.log(true && false);
```
// False

```

## g. console.log(false && true);
```
//False
```
## h. console.log(true || false);
```
//True

```

## i. console.log(false || true);
```
// True

```
## j. console.log(!0);
```
//True

```

## k. console.log(0 || "Hello");
```
// Hello

```
## l. console.log("" && "World");
```
// " "

```

## m.	let a = 10;
## let b = a++;
## console.log(a, b);
```
// 11 10

```
## n.	let a = 10;
## let b = ++a;
## console.log(a, b);
```
// 11 11

```

## o. console.log(null == undefined);
## console.log(null === undefined);
```
//  True
    False

```
## p.	console.log(NaN == NaN);
```
// False

```
## q.	let x = 5;
## console.log(x > 2 && x < 10 || x === 20);
```
// True

```
## 2.	The value of numb1 =?
## Let numb1 = 12
## Numb1 /= 3
```
// 4

```
## 3.	What does ‘a’ equal?
## Let a = 17 % 4
```
// 1
```
## 4.	What does x++ equals?
## let x = 3
## x++
```
// 3

```
## 5.	Create a Fahrenheit to Celsius converter
## C = ((F -32) * 5) / 9
```
// 4

```
## 6.	Create a discount percentage calculator
## discountPercentage = ((MRP – sellingPrice) * 100) / MRP
```
let MRP = prompt("Enter the MRP")
let SellingPrice = prompt("Enter the Selling Price")
let greeting = 'The discount % is'
alert(greeting + " " + ((MRP - SellingPrice) * 100) / MRP)

```
## 7.	Create a BMI Calculator
## BMI = Weight(kg) / (height(m) * height(m))
```
let weight = 80;
let height = 1.73;

let BMI = weight / (height * height);
console.log(BMI);
```