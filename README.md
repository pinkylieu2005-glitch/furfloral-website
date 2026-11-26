# Fur & Floral 웹사이트

Fur & Floral（新西兰奥克兰花艺工作室）的韩系风格网站。

- 单页网站：`index.html`（不需要安装任何东西，直接用浏览器打开即可）
- 内容与 https://www.furfloral.com/ 一致：导航、15 款花束与价格、婚礼/活动、五只猫咪、配送说明、页脚链接
- 所有 "Add to cart"、"Enquire now"、登录、购物车按钮都会跳转到 furfloral.com 上对应的页面
- 猫咪互动：点猫咪会喵喵叫、"让猫咪帮我选花"、爪印轨迹、右下角可以摸的 Mimi

## 用 GitHub Pages 上线
1. 打开仓库的 Settings → Pages
2. Source 选 "Deploy from a branch"，Branch 选 `main`，文件夹选 `/ (root)`
3. 保存后约 1 分钟，网站会出现在 `https://<你的用户名>.github.io/<仓库名>/`

## 换成真实照片
花束和猫咪目前是插画。新建 `images/` 文件夹放入照片后，可以把 `index.html` 里的插画换成 `<img src="images/xxx.jpg">`。
