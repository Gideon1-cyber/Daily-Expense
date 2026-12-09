# Daily Expense 手机应用

## 文件
- index.html：应用主体
- manifest.webmanifest：安装信息
- sw.js：离线缓存
- icon-192.png / icon-512.png：应用图标

## iPhone 安装
1. 将整个文件夹部署到支持 HTTPS 的静态网站托管服务（例如 GitHub Pages、Netlify）。
2. 用 iPhone Safari 打开部署后的 HTTPS 地址。
3. 点击 Safari「分享」→「添加到主屏幕」→「添加」。
4. 从主屏幕图标启动。

## 数据说明
- 记录保存在当前设备浏览器的本地存储中。
- 不会自动同步到其他设备，也不会自动上传云端。
- 在「统计与备份」中定期导出 JSON 备份；CSV 可用于 Excel。
- 清除 Safari 网站数据可能导致本地记录丢失。

这是一个可自行部署的 PWA 包。聊天中无法直接把应用写入 iPhone 或替用户完成网站托管。
