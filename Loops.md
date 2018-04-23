For and foreach loops can be used by adding `(varName:targetNumberOrArray)` next to the element's definition

```javascript
@button(i:4){
}
```

This will create 4 buttons. The value can be accessed as `this.i`

```javascript
@button(i:4){
    html:"I am number " + this.i
}
```
For foreach, an array must be entered on the right side
```javascript
@button(drink:[{name:"Tea",cost:2},{name:"Ayran",cost:2},{name:"Coffee",cost:4},{name:"Water",cost:1}]){
    html:"Order " + this.drink.name + " cost: "+ this.drink.cost
}
```