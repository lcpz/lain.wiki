## Usage

[Read here.](https://github.com/lcpz/lain/wiki/Widgets#usage)

## Requirements

It's recommend to use with [light](https://github.com/haikarainen/light) created by @haikarainen.

### Description

Shows current backlight value; provides tooltips and notifications.

```lua
local light = lain.widget.light()
```

## Input table

Variable | Meaning | Type | Default
--- | --- | --- | ---
`timeout` | Refresh timeout (in seconds) | integer | 5
`settings` | User settings | function | empty function
`cmd` | backlight command | string | `light`
`colors` | Bar colors | table | see [Default colors](https://github.com/lcpz/lain/wiki/alsabar#default-colors)
`notification_preset` | Notification preset | table | See [default `notification_preset`](https://github.com/lcpz/lain/wiki/alsabar#default-notification_preset)
`followtag` | Display the notification on currently focused screen | boolean | false

`cmd` is useful if you need to pass additional arguments to `light`. For instance, you may want to define `cmd = "light -k"` in order to set light with keyboard backlight.


`settings` can use the following variables:

Variable | Meaning | Type | Values
--- | --- | --- | ---
`light_now.level` | Volume level | integer | 0-100

With multiple screens, the default behaviour is to show a visual notification pop-up window on the first screen. By setting `followtag` to `true` it will be shown on the currently focused tag screen.

### Default colors

Variable | Meaning | Type | Default
--- | --- | --- | ---
`background` | Bar backgrund color | string | "#000000"

### Default `notification_preset`

```lua
notification_preset = {
    font = "Monospace 10"
}
```


## Output table

Variable | Meaning | Type
--- | --- | ---
`widget` | The widget | `wibox.widget.textbox`
`update` | Update `bar` | function
`tooltip` | The tooltip | `awful.tooltip`

## Buttons

If you want buttons, just add the following after your widget in `rc.lua`.

```lua
light.widget:buttons(awful.util.table.join(
    awful.button({}, 4, function() -- scroll up
        awful.spawn(string.format("%s -A %s", 'light', 5))
        light.update()
    end),
    awful.button({}, 5, function() -- scroll down
        awful.spawn(string.format("%s -U %s", 'light', 5))
        light.update()
    end)
))
```

## Keybindings

You can control the widget with keybindings like these:

```lua
-- Brightness
    awful.key({ }, "XF86MonBrightnessUp",
        function ()
            awful.util.spawn(light_up)
            light_lain.update()
        end,
              {description = "light +" .. light_step .. "%", group = "hotkeys"}),
    awful.key({ }, "XF86MonBrightnessDown",
        function ()
            awful.util.spawn(light_down)
            light_lain.update()
        end,
              {description = "light -" .. light_step .. "%", group = "hotkeys"}),
```