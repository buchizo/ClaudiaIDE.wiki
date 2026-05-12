## Settings Reference

Settings are available at **Tools → Options → ClaudiaIDE** menu or **Extensions → ClaudiaIDE → Open Settings** menu.

There are three option pages: **General**, **Light theme**, and **Dark theme**. Light/Dark theme pages share the same set of options. Which page is actually applied depends on the **Color theme to use** setting in the General page.

---

## General

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| Color theme to use | Enum | `Light` | Specifies which theme settings page to apply. `Light`: always use Light theme settings. `Dark`: always use Dark theme settings. `UseSystemSetting`: automatically switches based on the OS color scheme. |

---

### Image

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| Image background type | Enum | `Single` | Determines how the background image is provided. See the table below for all values. |
| Opacity | double | `0.35` | Background image opacity. Range: `0.00` – `1.00`. |

**Image background type values**

| Value | Description |
|-------|-------------|
| `Single` | Displays the single image specified by **File Path**. |
| `Slideshow` | Rotates through images in the folder specified by **Directory Path**. |
| `SingleEach` | Displays a different image from the folder for each opened editor tab. |
| `WebSingle` | Displays the image using the URL specified in the **Web Image** category. |
| `WebApi` | Fetches image URLs from a JSON API and runs a slideshow. The API is called on each image switch. |
| `SlideshowEach` | Runs an independent slideshow per editor window using images from the folder. |

---

### Single Image

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| File Path | string | `Images\background.png` | Absolute path to the background image file. Used when **Image background type** is `Single` or `SingleEach`. |

---

### Slideshow

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| Directory Path | string | `Images` | Absolute path to the folder containing background images. Used for `Slideshow`, `SingleEach`, and `SlideshowEach` types. |
| Update interval | TimeSpan | `00:30:00` | How often the image changes in slideshow mode. Format: `HH:mm:ss`. |
| Image animation interval | TimeSpan | `00:00:00` | Duration of the fade-in/fade-out animation when switching images. Format: `HH:mm:ss`. `00:00:00` disables animation. |
| Image extensions | string | `.png, .jpg` | Comma-separated list of file extensions to include in the slideshow (e.g. `.png, .jpg, .gif, .bmp`). |
| Loop Slideshow | bool | `true` | If `true`, the slideshow loops back to the first image after the last one. |
| Shuffle Slideshow | bool | `false` | If `true`, images are displayed in random order. |
| Include Subdirectories | bool | `false` | If `true`, images in subdirectories of **Directory Path** are also included. |

---

### Layout

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| Horizontal Alignment | Enum | `Right` | Horizontal position of the image. Values: `Left`, `Center`, `Right`. |
| Vertical Alignment | Enum | `Bottom` | Vertical position of the image. Values: `Top`, `Center`, `Bottom`. |
| Image Stretch | Enum | `None` | How the image is scaled to fit the editor. See table below. |
| Max Width | int | `0` | Maximum width (pixels) the image can fill. `0` means no limit. Only applies when **Image Stretch** is `None`. |
| Max Height | int | `0` | Maximum height (pixels) the image can fill. `0` means no limit. Only applies when **Image Stretch** is `None`. |
| SoftEdge Width (X axis) | int | `0` | Width of the soft (feathered) edge applied to the left/right sides of the image. `0` disables it. |
| SoftEdge Width (Y axis) | int | `0` | Width of the soft (feathered) edge applied to the top/bottom sides of the image. `0` disables it. |
| Blur radius | int | `0` | Blur amount applied to the background image. `0` disables blur. Max value is half the smaller image dimension minus 1. High values may reduce performance for GIFs and videos. |
| Blur method | Enum | `Gaussian` | Algorithm used for blurring. `Gaussian`: soft translucent blur. `Box`: linear blur. Hardware acceleration is recommended. Only used when **Blur radius** > 0. |
| Image tile mode | Enum | `None` | How the image is tiled within the editor. See table below. Does not affect the IDE-wide background. |
| Base tile image relative width | double | `1` | Relative width of the base tile unit. Range: `0.00` – `1.00`. Only meaningful when **Image tile mode** is not `None`. |
| Base tile image relative height | double | `1` | Relative height of the base tile unit. Range: `0.00` – `1.00`. Only meaningful when **Image tile mode** is not `None`. |
| Image horizontal position in ViewBox | double | `0` | Horizontal offset of the image within the WPF ViewBox. |
| Image vertical position in ViewBox | double | `0` | Vertical offset of the image within the WPF ViewBox. |
| Base tile image horizontal position in ViewPort | double | `0` | Horizontal origin of the tile base in the WPF ViewPort. |
| Base tile image vertical position in ViewPort | double | `0` | Vertical origin of the tile base in the WPF ViewPort. |

**Image Stretch values**

| Value | Description |
|-------|-------------|
| `None` | Image is displayed at its original size. **Max Width** / **Max Height** limits apply. |
| `Uniform` | Image is scaled proportionally to fit within the editor without cropping. |
| `UniformToFill` | Image is scaled proportionally to fill the editor entirely; may be cropped. |
| `Fill` | Image is stretched to exactly fill the editor, ignoring aspect ratio. |

**Image tile mode values**

| Value | Description |
|-------|-------------|
| `None` | No tiling. Image is displayed once (default). |
| `Tile` | Image is repeated to fill the editor. |
| `FlipX` | Alternating tiles are flipped horizontally. |
| `FlipY` | Alternating tiles are flipped vertically. |
| `FlipXY` | Combination of `FlipX` and `FlipY`. |

> When using any tile mode other than `None`, set **Base tile image relative width** and **Base tile image relative height** to a value other than `1` to control the tile size.

Notes: Ver 3.0.3+ support tiled image like as [WPF Tiling behavior](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/graphics-multimedia/tilebrush-overview?view=netframeworkdesktop-4.8#tiling-behavior).

---

### Scope

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| Expand to IDE | bool | `false` | If `true`, the background image is applied to the entire IDE window. If `false`, it is applied only to the text editor background. You may need to reopen the editor window for this setting to take effect. |
| Background image limit to only editor window | bool | `false` | If `true`, the background image is shown only in the main code editor. If `false`, other code-related controls (e.g. peek definition) also show the background. |
| Is transparent to content margin | bool | `false` | If `true`, areas such as the navigation bar, horizontal scroll bar, and vertical scroll bar become transparent, allowing the background image to show through. You may need to reopen the editor window for this setting to take effect. |
| Is transparent to sticky scroll | bool | `false` | If `true`, the sticky scroll area becomes transparent, allowing the background image to show through. You may need to reopen the editor window for this setting to take effect. |
| Sticky scroll background color | string | `#00000000` | Background color applied to the sticky scroll area when **Is transparent to sticky scroll** is `true`. Must be an HTML color code with alpha channel, e.g. `#B0A6ACAF`. |
| Editor background color | string | *(empty)* | Overrides the background color of the editor area. Must be an HTML color code with alpha channel, e.g. `#B0A6ACAF`. If empty, ClaudiaIDE does not explicitly set the editor background color. |

---

### Web Image

Used when **Image background type** is `WebSingle`.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| Url | string | *(empty)* | URL pointing directly to the image file to display. |

---

### Web API (Slideshow using Web API)

Used when **Image background type** is `WebApi`.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| API Endpoint | string | *(empty)* | URL of the API that returns a JSON object containing the image URL. |
| JSON-Key | string | *(empty)* | Key in the JSON response whose value is the image URL. Common examples: `url`, `src`, `img`, `image`. JSONPath expressions are also supported, e.g. `$.images[0].url`. |
| Download Interval | TimeSpan | `00:05:00` | How often the API is called to fetch the next image. Format: `HH:mm:ss`. |

---

### Examples

- Default
  - Image Stretch: `None`
  - Horizontal Alignment: `Right`
  - Vertical Alignment: `Bottom`
  - Opacity: `0.35`
    ![ex1](images/settings/ex1.png)
- Expand to IDE
  - Expand to IDE: `true`
  - Image Stretch: `UniformToFill`
    ![ex2](images/settings/ex2.png)
- Sticky scroll and content margin
  - Is transparent to content margin: `false`
  - Is transparent to sticky scroll: `false`
    ![ex3](images/settings/ex3.png)
  - Is transparent to content margin: `true`
  - Is transparent to sticky scroll: `true`
  - Sticky scroll background color: `#a0c02020`
    ![ex4](images/settings/ex4.png)

---

## Tips

- Is it not possible to display a background image in Solution Explorer?
  - ClaudiaIDE support to only text editor background or IDE.
  - However, by using the `Expand to IDE` option in conjunction with other transparency extensions, you can set a background image for the entire IDE, including the Solution Explorer.
    - [Transparency Theme](https://marketplace.visualstudio.com/items?itemName=pengweiqhca.transparency)
  - In principle, by setting the transparency of the area where you want to display the image to 0 in the theme editor, the background becomes transparent, and the image displayed at the bottom (i.e., the IDE itself) will be displayed.