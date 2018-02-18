### Creating Elements
Elements can be defined simply by adding **@** prefix.
```javascript
@{
}
```

This will simply create an element. By default, the tag is **div**

The class name and id are specified similiarly to css

```css
@tag.class.name#id{
}
```

Created elements will be stored inside karbid.elements object. You can acces them by adding `karbid.elements.elementId`

### Child Elements

Elements can be created inside other elements simply writing them inside the element.

```
@#parent{
    @#child{
        @#child2{
        }
    }
}
```

### Properties

```
@#element{
```