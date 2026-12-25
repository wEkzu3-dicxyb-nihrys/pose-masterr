POSE MASTER 2.0 升级包

内容：
- index.html：新版应用（300 个姿势、每个姿势 3 个参考图片位）
- manifest.webmanifest：iPhone 主屏幕应用配置
- sw.js：基础离线缓存
- icon.svg：应用图标

姿势分布：
城市街道 45；建筑地标 40；咖啡店 35；海边与日落 35；旅行日常 40；夜景街拍 35；朋友合照 30；创意构图 40。合计 300。

更新 GitHub Pages：
1. 解压本 ZIP。
2. 打开原 GitHub 仓库 pose-masterr 的 Code 页面。
3. 选择 Add file -> Upload files。
4. 上传并覆盖 index.html、manifest.webmanifest、sw.js、icon.svg。
5. 点击 Commit changes。
6. 等待 GitHub Pages 自动部署完成，再打开原网站网址。

提示：每个姿势的 3 张参考图通过外部图片服务按场景关键词加载，需要联网；外部图片可能因服务端匹配结果而有风格差异。收藏与拍摄进度保存在当前浏览器本地。若旧版页面仍显示，请在 Safari 刷新页面，必要时关闭旧标签页后重新打开。
