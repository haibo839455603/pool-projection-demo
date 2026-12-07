# Pool Projection Coach · 台球投影教练

An offline prototype for projecting aim guides onto a pool table. Load a sample layout or open a still photo, verify ball positions, then choose a direct shot and align the projected output to the rails.

1. Download the repository ZIP, extract it, and open `index.html` in Chrome or Edge.
2. Try the sample layout. For a photo, mark the four inside rail corners clockwise from the top left. Place balls manually or use experimental detection for separated balls on green cloth, then verify their positions.
3. Enter fullscreen projection. Drag the four handles to align the rails. On a calibrated table, compare the nine reference crosses to known positions. Press C to hide guides, B to blank the output and Esc to exit.

The demo processes images locally. Shot suggestions use static positions and idealized pockets. Live tracking, cushion shots and on-site calibration accuracy are outside the current demo scope.

## 中文说明

下载并解压后，用 Chrome 或 Edge 打开 `index.html`。可以直接加载示例，或标定台面照片的库边四角并核对球位。选定直线入袋路线后，把浏览器移到投影显示器并进入全屏。使用四个角点和九个十字线核对对齐。C 隐藏校准线，B 黑屏，Esc 退出。

球台和投影机的型号、台面尺寸和依照步骤就能复现的误差，都是有用的试用反馈。欢迎提交 Issue，描述环境和操作步骤。分享照片前请取得许可。
