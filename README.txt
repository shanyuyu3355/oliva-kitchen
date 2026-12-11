OLIVA 地中海厨房 · 1.0.1

【部署方式】
1. 在电脑打开 https://github.com/new ，创建一个 Public 仓库，例如 oliva-kitchen；勾选 Add a README file。
2. 解压部署包，将 index.html、style.css、app.js、data.js、manifest.webmanifest、sw.js、icon-192.png、icon-512.png 和 .nojekyll 上传到仓库根目录（不要再套一层目录）。README.txt 可上传。GitHub 网页上传入口是 Add file > Upload files；提交 Commit changes。
3. Settings > Pages > Build and deployment，Source 选 Deploy from a branch；Branch 选 main（或实际默认分支），目录选 /(root)，Save。等待 GitHub 显示发布地址。
4. iPhone 用 Safari 打开 GitHub Pages 的 https 地址（不是 github.com 仓库页面）。分享 > Add to Home Screen > Open as Web App > Add。
5. 第一次联网进入各页面后，可用飞行模式测试离线运行。若不行，联网重开后再试。保持网址不变，升级时替换文件并修改 sw.js 的 CACHE 版本。

【独立 HTML】
另附 OLIVA.html，供电脑双击打开，无需服务器，功能与网页版本相近，但本地文件的存储行为因浏览器而异，不可替代 HTTPS PWA 的 iPhone 安装方式。

【数据与限制】
314 种食材，其中 84 项香草/调味相关条目；38 项有单独的调味使用说明。55 道料理（传统菜式的原创家常健康改编与原创组合），34 套公式。营养估算仅涵盖部分食材的典型参考数值，未逐条核对 USDA，不含完整钠及饱和脂肪。食谱配方尚未试做或逐一核查传统来源。首次版未集成食品图片，无 AI API。库存匹配按名称及是否拥有计算，不按重量扣减；生成的自由料理为规则草案。个人数据存本地，不跨设备自动同步；请定期导出 JSON 至 iCloud Drive 或电脑。公开 GitHub 仓库不包含用户实际库存或笔记，不要上传自己的备份。

【测试】
在 Chromium 390px 移动视口测试首页、搜索、份数调整、收藏、购物清单、笔记、组合生成、食材和公式详情、营养计算，以及模拟存储写入，未发现运行时错误。当前环境阻止本地 URL 导航，不能验证真实浏览器持久化、Service Worker 离线或实际 iPhone 安装。部署后须复测。

【1.0.1】修复自由料理风味按钮命名冲突；保持本地数据键不变。已部署用户请替换 app.js 和 sw.js，联网重开应用。
