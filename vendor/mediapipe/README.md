# MediaPipe 手部识别（本地副本）

作品通过相对路径引用，离线可用，不走任何 CDN。2026-12-01 经用户确认后下载。

| 文件 | 来源 | 校验 |
|---|---|---|
| vision_bundle.mjs、wasm/vision_wasm_internal.js、wasm/vision_wasm_internal.wasm | npm 包 @mediapipe/tasks-vision 1.2.3（Apache-2.0，Google 发布），`npm pack --ignore-scripts` 取包，未执行安装脚本 | 包 sha512 与 npm 官方 integrity 一致 |
| models/hand_landmarker.task | storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/ | md5 与 Google 返回的 x-goog-hash 一致（FTGEMOo4UWcP6ZFBFqnPrQ==） |

## 用法
作品页面需通过本地 http 服务打开（服务根目录设为 vibe_replicas，这样 `../vendor/` 能访问到），用 `<script type="module">`：

```js
import { FilesetResolver, HandLandmarker } from '../vendor/mediapipe/vision_bundle.mjs';
const fileset = await FilesetResolver.forVisionTasks('../vendor/mediapipe/wasm');
const hand_landmarker = await HandLandmarker.createFromOptions(fileset, {
    baseOptions: { modelAssetPath: '../vendor/mediapipe/models/hand_landmarker.task', delegate: 'GPU' },
    runningMode: 'VIDEO',
    numHands: 2,
});
```

## 注意
- 需要 WebGL：无头 Chrome 测试时不要加 `--disable-gpu`，改用 `--use-angle=swiftshader --enable-unsafe-swiftshader`，否则报 `reading 'activeTexture'`。
- 摄像头要求页面来自 localhost 或 https；双击 index.html 用 file:// 打开时模块加载和摄像头都不可用。
