# Interactive 3D Christmas Tree · V28 Public

以 Three.js、Canvas 和 MediaPipe 实现的互动圣诞树，包含双圈电影开场、极光雪景、锥形螺旋相框、能量扩散、照片飞行放大、烟花和五种手势。公开模板不含原私人照片、姓名或私人情书。

## 快速运行

无需 npm、编译或后端。仓库根目录的 `index.html` 即主程序。

```bash
python -m http.server 8000
```

打开 `http://localhost:8000`。摄像头需要 localhost 或 HTTPS 和浏览器授权；照片、手势模型与 WASM 依赖外部网络。没有网络或未授权摄像头时可选择鼠标/触屏模式，网图失败会显示内置示例占位。

## 操作

| 功能 | 摄像头手势 | 鼠标 / 触屏 |
|---|---|---|
| 聚合 | 握拳 | 双击中心树体 |
| 扩散 | 张掌 | 双击中心树体 |
| 查看相框 | OK（松开回位） | 单击照片、再次点击收起 |
| 烟花 | 比耶 | 单击空白区域 |
| 旋转 | 摇滚手势左右移动，回中或解除后恢复自动慢旋 | 左右拖动 |

## 复刻与定制

- 修改 `index.html` 中 `demoPhotos` 数组，替换为自己有权使用的图片 URL 或相对于根目录的图片路径，例如 `assets/photo-01.jpg`。保留 20 张可复现默认布局。
- 搜索 `送给你的圣诞祝福`、`SEASON’S GREETINGS`、`let text=` 和 `const notes=`，修改通用祝福。
- 页面内也可以选择本地照片临时替换（不上传、刷新后恢复默认）。不要将私人图片或个性化文案提交到公开仓库。
- 修改手势识别 `classify`、`processHands` 以及 `lights` / `drawPhotoFrame`，调整交互或相框动画；内嵌 3D 模块位于 `id="aurora"` 的 JSON 中。

## GitHub Pages 部署

1. 推荐从空目录、新建公开仓库（不要直接公开曾经含私人照片的 Git 历史）。
2. 解压本包，把根目录文件提交到 `main`。
3. GitHub → Settings → Pages → Deploy from a branch → `main` / `(root)` → Save。
4. 打开 Pages 提供的 HTTPS 地址，分别测试无摄像头模式、图片、摄像头授权、全部手势和手机端。

Netlify 也可部署根目录，发布目录为 `.`，无需构建命令。

## 隐私和依赖

摄像头图像通过本页 MediaPipe 在浏览器端处理；代码不上传手部视频或用户选择的本地图片。外部图像及模型请求会连接相应服务，外部服务仍可能收集常规请求信息。图片来源、第三方许可与音乐说明见 `THIRD_PARTY_NOTICES.md`。外部资源未下载进压缩包；不同网络环境下可用性不同。

仓库所有者选择公开发布，暂不对新增代码授予额外许可。第三方代码、字体和素材继续适用各自的许可证与使用条款，详见 `THIRD_PARTY_NOTICES.md`。
