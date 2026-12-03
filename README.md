# 广州攻略 iPhone 主屏幕版

这是一份适合 iPhone 主屏幕打开的网页 App（PWA）静态包，内容为“大元帅府—洲头咀—太古仓游玩攻略”。不是 App Store 原生 IPA。

## GitHub Pages 试用版

试用地址：<https://zzlss3150us.github.io/guangzhou-guide-iphone-pwa/>

这是公开仓库中的静态站点，攻略页面和图片对所有人可见。GitHub Pages 托管在境外，在中国大陆能否稳定访问不保证。

## 已做的适配

- 去掉启动时调用的境外地图瓦片与 Google Fonts；系统字体替代在线字体。
- 保留原攻略文字、图片、交互卡片，并始终显示文件内自带的静态地图图像。
- 加入 PWA 图标、主屏幕显示模式和 Service Worker；首次在线打开并缓存后，攻略正文与内嵌图片可离线查看。
- Apple 地图导航及资料来源链接只会在用户点按时跳转，不影响页面启动；导航仍需相应地图服务和网络。

## 安装到 iPhone 主屏幕

1. 把本目录**全部文件**部署到一个中国大陆可直连的 HTTPS 静态网站，保持文件在同一目录（至少包括 `index.html`、`manifest.webmanifest`、`service-worker.js` 和三个 PNG 图标）。
2. 在 iPhone 上用 Safari 打开 `https://你的域名/` 或 `https://你的域名/index.html`，等待页面完整加载一次。
3. 点 Safari 的“分享”按钮，选择“添加到主屏幕”，再点“添加”。之后可从 iPhone 桌面图标启动。
4. 首次打开时保持联网几秒，让 Service Worker 缓存完成；之后可断网验证攻略和图片仍可读。

PWA 必须从 HTTPS 网站打开（本机 `file://` 只能预览，不能安装到主屏幕）。本试用版使用 GitHub Pages，没有购买域名或配置中国大陆云主机；在大陆是否能稳定访问需自行测试。若日后部署在中国大陆服务器，域名备案及 HTTPS 需按所选云服务商的要求办理。

## 本地预览

在电脑上直接打开 `index.html` 可以查看页面；Service Worker 离线缓存与 iPhone 主屏幕安装要通过 HTTPS 网站才能启用。
