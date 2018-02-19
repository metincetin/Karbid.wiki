For and foreach loops can be used by adding `(varName:targetNumberOrArray)` next to the element's definition

```javascript
@button(i:4){
}
```

This will create 4 buttons. The value is saved as an attribute.

```javascript
@button(i:4){
    html:"I am number " + this.getAttribute("i")
}
```
For foreach, an array must be entered on the right side
```javascript
@button(drink:[{name:"Tea",cost:2},{name:"Ayran",cost:2},{name:"Coffee",cost:4},{name:"Water",cost:1}]){
    html:"Order " + JSON.parse(this.getAttribute("drink")).name + " cost: "+ JSON.parse(this.getAttribute("drink")).cost
}
```
As value are saved as string, `JSON.parse` must be called in order to convert it into an object.