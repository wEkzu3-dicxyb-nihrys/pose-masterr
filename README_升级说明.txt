POSE MASTER 2.1｜本地图片版

本次修复：
- 移除 loremflickr 等外部图片请求。
- 16 张写实风格 AI 生成参考图已直接嵌入 index.html。
- 每个姿势仍显示 3 张参考图；本地图库在 300 个姿势之间循环搭配。
- 图片不依赖外部图片服务器，网页部署完成后可随页面一起加载；页面及图标由 Service Worker 缓存。
- 保留 300 个姿势、场景分类、搜索、难度筛选、随机抽取、收藏和拍摄进度。

重要说明：当前版本内置的是 16 张 AI 生成的写实风格示意图，并非 900 张独立的真实摄影作品。由于图库数量有限，同一组图片会在不同姿势中重复搭配。若要 900 张各不相同的真实旅拍照片，需要另外取得并整理有授权的照片素材。

更新 GitHub Pages：
1. 解压本 ZIP。
2. 在仓库 pose-masterr 中进入 Code -> Add file -> Upload files。
3. 上传并覆盖 index.html、sw.js、manifest.webmanifest、icon.svg。
4. Commit changes。
5. 等待 Pages 部署完成后，Safari 关闭旧标签页并重新打开网站；若仍显示旧版，可清除该网站数据或等待缓存更新。

收藏和拍摄进度仍保存在当前浏览器的 localStorage 中。