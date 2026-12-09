# Christmas Tree v17.6

一棵零依赖、响应式的交互式圣诞树，可直接部署到 GitHub Pages。

## 功能

- 粒子圣诞树、飘雪与星光动画
- 鼠标或触屏拖动旋转、滚轮缩放
- 点击树景许愿，或按 `空格` / `Enter` 点亮
- 轻动效模式与 `prefers-reduced-motion` 支持
- 单文件 HTML，无外部资源与构建步骤

## 本地预览

直接打开 `index.html`，或在项目目录运行：

```bash
python -m http.server 8080
```

然后访问 <http://localhost:8080>。

## GitHub Pages

站点从 `main` 分支根目录发布。更新 `index.html` 后推送到 GitHub 即可自动刷新。
