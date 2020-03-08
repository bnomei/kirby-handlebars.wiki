## Performance

[LightnCandy](https://github.com/zordius/lightncandy) is extremely fast and lightweight since its compiled to raw PHP just like [Blade Templates](https://github.com/search?q=kirby-cms+blade). Templates are only precompiled to native PHP on modification. This could be disabled with the `lnc` setting but you really should not.

## Build-In Cache

Render output is **not** cached by default. You can activate it using the `render` setting. The render cache is de-validated if either template or data is modified. But since a hash of the data is created every time this has a slight performance impact.

## Cache using the Lapse Plugin

A faster and more robust solution would be to utilize the [Lapse Plugin](https://github.com/bnomei/kirby3-lapse) inside the controllers or models. It can automatically and efficiently take care of tracking the modification of Kirby Objects **without** creating a data hash. Further more Kirby Objects will automatically be stored as `array/string/int/float/bool/null`. For example you do not have to call `->value()` on every field.

## Settings

| bnomei.handlebars.        | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| render | `false` | cache render based on hash of data |
| files | `true` | cache paths of template and partial files |
| lnc | `true` | cache compiled php |