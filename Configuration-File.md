Nex-Board is using a YAML configuration file named `config.toml`.

I'll show you its sample below:

```yaml config.toml
text_size = 1080.0
window_width = 1920.0
camera_offset = 0.0
```

`text_size` property will decide font size, and the unit is `px`. So, this example will set font size to 1080px.

`window_width` property will decide virtual window size. If you want to run with 2 or more monitors, you should set this property to total width of used monitors, and the unit is `px`.

`camera_offset` property will decide showing area from virtual window by offset. If you want to run with 2 or more computers or windows, you should set this property, but if you not, you should set to `0.0`.