# ASCII Christmas Tree ✋🎄

An ASCII-art Christmas tree you grow with your hands. Everything on screen is text characters; sound is synthesized live with the Web Audio API. Hand tracking runs **locally in your browser** with MediaPipe Hands — no video is uploaded anywhere.

用手势让一棵字符圣诞树长出来。手势识别在浏览器本地运行，摄像头画面不会上传。

**▶ Play:** open the GitHub Pages link of this repo in Chrome, click **PLAY**, allow the camera.

## How to play

| Step | Gesture | Key |
|---|---|---|
| Trunk | Make a fist, then open it | 1 |
| Grow | One hand open, other index finger draws a circle | 2 |
| Star | Snap your fingers | 3 |
| Lights | Draw another circle | 4 |
| Gifts | Open both hands together | 5 |
| Reindeer | Make a heart with both hands | 6 |

Anytime: **Snow** — reach in from the top and rub your fingers. **Spin** — twist your hand like screwing in a light bulb.

Keys: `R` restart · `Space` pause · `H` hide/show guide · `C` big/small camera · `T` spin.
No camera? The film plays by itself.

## Run locally

It is a single `index.html`. Camera access needs `https://` or `localhost`, so either use GitHub Pages or run:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## License

MIT
