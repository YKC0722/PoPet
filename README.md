# PoPet V23 — GitHub Pages

1. 解压 ZIP，将里面的全部内容（不是 ZIP 文件本身）上传到 GitHub 仓库根目录。保持 assets 文件夹结构。
2. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save。
3. 使用 GitHub Pages 给出的地址打开游戏。

本地测试：在本目录运行 `python -m http.server 8000`，浏览器打开 http://localhost:8000/ 。

图片保持 V22 原始编码，没有重新压缩；重复图片共用文件。CSS 按原顺序分离。游戏逻辑与存档键保持原样。当前仍沿用 V22 的图片预加载逻辑，并非按需加载。不同网址的浏览器存档不会自动迁移。音乐由 JavaScript 生成。
