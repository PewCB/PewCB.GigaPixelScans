# PewCB.GigaPixelScans
Microscope scans of the PCBs with tiled viewer to embed into other sites

https://github.com/user-attachments/assets/88b209bd-0a9a-4fee-bfbd-f91dcbd67a95

## Local viewing

Open a board's `localViewer.html` directly in your browser. No web server or internet connection is required; keep the viewer alongside its matching `_files` tile folder in your local copy of the repository.

- [coreXYcontroller](./coreXYcontroller/localViewer.html)
- [stm32blink](./stm32blink/localViewer.html)
- [TestBoardBottom](./TestBoardBottom/localViewer.html)
- [TestBoardTinned](./TestBoardTinned/localViewer.html)
- [weatherStation](./weatherStation/localViewer.html)

## Viewer URL parameters

Pan or zoom to a detail, then use **Share → Copy**. **Share current position** is checked by default. Uncheck it to share the whole board while keeping the display settings. When you open a local file, Share uses the board's public GitHub Pages address.

The address bar also follows the view after you stop moving, without reloading the page or adding a browser history entry for every move. Some browsers restrict address changes for local files.

Add `?` before the first parameter and `&` between parameters. The five switches default to on. Use `0`, `false`, `off` or `no` to disable a switch and `1`, `true`, `on` or `yes` to enable it.

| Parameter | Default | What it controls |
| --- | --- | --- |
| `header` | On | Top bar with the board name and controls. Hiding it also hides the Share button. Pan and zoom gestures still work. |
| `minimap` | On | Overview of the board in the lower right. |
| `scale` | On | Physical ruler in the lower left. Its length updates as you zoom. |
| `measure` | On | Makes the Measure button available in the header. Set `measure=0` to disable it independently of the scale. |
| `share` | On | Share button and automatic address updates. With `share=0`, the viewer still opens a supplied region. |
| `roi` | Whole board | Visible rectangle as `x,y,width,height` in full-resolution image pixels. The origin is the top left, with X increasing right and Y down. A different screen shape may show extra area around the rectangle. |

### Measure a distance

Select **Measure** and click the first point. Move the pointer or drag to preview the distance, then click the second point to lock it. Zooming keeps the endpoints attached to the image. Click again to replace the ruler. Press **Esc** or select **Measure** again to clear it and return to panning.

Distances use the scan calibration in millimeters. Accuracy depends on calibration and where you place the endpoints. Shared links include the view only, so recipients can make their own measurements.

### Examples

For example, [open a 1,200 × 800 pixel region](https://pewcb.github.io/PewCB.GigaPixelScans/stm32blink/?roi=18000,18000,1200,800) or [open the board without overlays](https://pewcb.github.io/PewCB.GigaPixelScans/stm32blink/?header=0&minimap=0&scale=0&share=0&measure=0).

To embed a specific region without controls, combine all six parameters.

```html
<iframe title="STM32 board detail" width="800" height="500"
  src="https://pewcb.github.io/PewCB.GigaPixelScans/stm32blink/?header=0&amp;minimap=0&amp;scale=0&amp;share=0&amp;measure=0&amp;roi=18000,18000,1200,800">
</iframe>
```

<!-- boardscope-scan-index:start -->
## Scan index

| Board | Public viewer | Description |
| --- | --- | --- |
| [coreXYcontroller](./coreXYcontroller/README.md) | [Open scan](<https://pewcb.github.io/PewCB.GigaPixelScans/coreXYcontroller/>) | Explore the coreXY2 PCB in a high-resolution microscope scan. Pan across the board and zoom into components, solder joints and traces with PewCB. |
| [stm32blink](./stm32blink/README.md) | [Open scan](<https://pewcb.github.io/PewCB.GigaPixelScans/stm32blink/>) | Explore the stm32blink PCB in a high-resolution microscope scan. Pan across the board and zoom into components, solder joints and traces with PewCB. |
| [TestBoardBottom](./TestBoardBottom/README.md) | [Open scan](<https://pewcb.github.io/PewCB.GigaPixelScans/TestBoardBottom/>) | Explore the TestBoard PCB in a high-resolution microscope scan. Pan across the board and zoom into components, solder joints and traces with PewCB. |
| [TestBoardTinned](./TestBoardTinned/README.md) | [Open scan](<https://pewcb.github.io/PewCB.GigaPixelScans/TestBoardTinned/>) | Explore the TestBoard PCB in a high-resolution microscope scan. Pan across the board and zoom into pads and traces with PewCB. |
| [weatherStation](./weatherStation/README.md) | [Open scan](<https://pewcb.github.io/PewCB.GigaPixelScans/weatherStation/>) | Explore the weatherStation PCB in a high-resolution microscope scan. Pan across the board and zoom into components, solder joints and traces with PewCB. |
<!-- boardscope-scan-index:end -->
