# Map show video

A static web application that displays an interactive map with location markers. Users can click markers to view video content associated with each location.

## Features

- Custom background image map (no external map library)
- Percentage-based marker positioning
- Chinese language interface
- Pure HTML/CSS/JavaScript (no build step)
- Video display per location
- Mobile-first responsive design

## Getting Started

Run locally:
```bash
python3 -m http.server 8080
# or
npx serve
```

Open your browser to `http://localhost:8080`

## Electron 桌面版

首次准备桌面版需要联网，并在 `PATH` 中提供 Node.js 24、npm、`ffmpeg`（支持 `libx264`）和 `ffprobe`：

```bash
npm ci
npm run videos:prepare
npm start
```

准备命令下载 20 个地点视频和片尾，将它们保存为 `assets/videos/` 下的 MP4。已有的 H.264 视频不重新编码，其他视频转为 H.264 以提高跨平台兼容性。已有文件不重复下载；如需更新某个视频，删除对应的 `location-<id>.mp4` 或 `outro.mp4` 后重新准备。视频不提交到 Git。构建会检查这 21 个文件是否齐全。

地图、地点数据和全部视频均随桌面应用打包；桌面版运行时无需联网，也不需要启动本地服务器或安装 FFmpeg。普通网页版本仍使用原有在线视频。

### Linux x64

在 Linux x64 上执行：

```bash
npm run build:linux
```

生成的 AppImage 无需安装：

```bash
chmod +x dist/map-show-video-0.5.1-linux-x86_64.AppImage
./dist/map-show-video-0.5.1-linux-x86_64.AppImage
```

如果系统未配置 FUSE，可加 `--appimage-extract-and-run` 启动。

### Windows x64

准备好视频后，在 Linux 或 Windows 上运行 `npm run build:win`，生成 `dist/map-show-video-0.5.1-win-x64.zip`。在 Windows 上解压整个 ZIP，再运行 `云游韶山.exe`；不要单独移动 `.exe`。已在 Linux 上完成交叉构建并校验包内视频，尚未在原生 Windows 上运行测试。

## Project Structure

```
assets/          # Static assets (background image, icons)
data/            # Location data (locations.json)
electron/        # Electron main process
index.html       # Main HTML page
main.js          # Core JavaScript logic
styles.css       # Styles
```

## Data Format

Location data is stored in `data/locations.json` with percentage-based coordinates for marker positioning on the background image.
