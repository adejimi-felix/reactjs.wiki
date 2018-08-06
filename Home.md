Welcome to the reactjs wiki!
# Important Points about ECMA SCRIPT 2015
ECMA SCRIPT 2015 also known as ES6 is the standard implementation updates for JavaScript published in June 2015. It's mostly syntax constructs for complex javascript applications. Some of the features are constant, let, arrow function, promises, classes, modules, typed arrays, collections (such as maps and sets), string interpolation, default parameters, for/of loop and some other features.


## const
* const is an immutable variable. It's a variable that cannot be re-assigned new content.
* Note well that it's the variable itself that cannot be re-assigned but it's content can be changed especially where the content is an object.

`const PI = 3.14;`
`const student = {id:3, name:"Felix Adejimi"};`
`var user = student;`
`user.name = "Jude Elile"; // content of const variable named student changed!`

## let
* To declare a variable within a block - (block-scoped variable)
`var y = 15;`
`//here y is still 15.`
`if (true) {`
`let y = -3;`
`//here y is not 15 but 3.`
`}`
`//here again y remains 15.`

## Arrow Function
* more expressive, closure syntax.
* variant 1 - with map function
`var evens = [2, 4, 6, 8, 10]; `
`var odds = evens.map(v=>v+1);`
`console.log(odds); // [3, 5, 7, 9, 11] `

* variant 2 - forEach() function
`var numbers = [1, 2, 3, 5, 8, 11, 16];`
`var evens = [];`
`numbers.forEach(n => {`
  `if((n % 2) === 0)`
`evens.push(n); `
`});`
`console.log(evens); // [2, 8, 16]`




