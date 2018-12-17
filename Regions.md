Region is a part of the karbid code that is rendered manually.

A region can be defined between `region name` and `endregion` lines.

`karbid.regions.regionName.render()` should be called in order to render the region.

#### Example
```css
@div#exampleParent{
    region hello
    @h2{
        "Hello world!"
    }
    endregion
}

@button{
    "Click me!"
    click:{{
        karbid.regions.hello.render()
    }}
}
```