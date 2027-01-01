# starry 图标与启动图

- `sources.txt` 列出 0.9.2 版本图标位图的相对路径，`sync` 工作流会从上游 `concord-net/FlClash` 的 `v0.9.2` 标签下载这些文件并覆盖到待构建源码。
- `starry/patch/xml/` 里是 0.9.2 版的矢量图标与 Android 启动画面 XML（自适应图标、TV 图标、启动主题、图标背景色）。
- 想换成自己的图：在本目录按相同相对路径放文件（例如 `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.webp` 或 `assets/images/icon.png`），构建时会用它覆盖 0.9.2 下载结果。
