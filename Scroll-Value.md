# Scroll Value Behaviour

![Doomscrolling...](block:create:rotation_speed_controller)

This device is attached to ***any*** existing Smart Block Entity with the Scroll Value Behaviour. This includes the likes of the Rotation Speed Controller and the Weighted Ejector.

This is an example of how to access the device.
```lua
local d = require("devices")
local scroll = d:find("scroll_value")
print(scroll:getScrollValue())
```

## Custom Implementations
- [Weighted Ejector](https://github.com/TechTastic/oc2r-create/wiki/Weighted-Ejector-Scroll-Value)
- [Creative Motor](https://github.com/TechTastic/oc2r-create/wiki/Creative-Motor-Scroll-Value)

## API
Device name: `scroll_value`

### Methods
`getScrollValue():number`

This method gets the current scroll value.
- Returns the configured scroll value.

`setScrollValue(value:number)`

This method sets the scroll value
- `value` is a number representing the new scroll value.