# 网页小作品

## 指尖琴 · PINCH HARP（`pinch_harp/`）

对着摄像头用手指弹琴：拇指和食指捏一下弹一个音，捏住上下划能连奏，屏幕左半边的手弹低音、右半边弹旋律。不开摄像头也能看自动演示（弹江苏民歌《茉莉花》）。

- 打开网页后点「打开摄像头开始」，浏览器询问时允许使用摄像头。
- 摄像头画面只在你的浏览器里本地处理，不会上传到任何地方。
- 按键：M 静音，P 暂停，D 演示，C 摄像头。

## 第三方文件

`vendor/mediapipe/` 是 Google MediaPipe 的手部识别库和模型，按 Apache License 2.0 发布（https://www.apache.org/licenses/LICENSE-2.0），未做修改：

- `vision_bundle.mjs`、`wasm/`：npm 包 @mediapipe/tasks-vision 1.2.3
- `models/hand_landmarker.task`：MediaPipe 官方手部关键点模型
