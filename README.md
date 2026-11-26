# Fur & Floral 網站

Fur & Floral（新西蘭奧克蘭花藝工作室）的韓系風格網站，排版跟照 Canva 設計。

- 網站：`index.html`（唔使安裝任何嘢，用瀏覽器打開就得）
- 內容同 https://www.furfloral.com/ 一樣：導航、15 款花束同價錢、婚禮/活動、五隻貓、送貨資料、頁尾連結
- 所有 Add to Cart、Enquire Now、Login、Cart 按鈕都會去 furfloral.com 對應嘅頁面
- 貓貓互動：㩒貓會喵喵叫、「Let a cat pick my bouquet」、爪印軌跡、右下角可以摸嘅 Mimi

## 放真相（自動顯示）
喺倉庫新建 `images` 資料夾，用以下檔名上傳 `.jpg` 相片，網站就會自動用相片代替插畫：

| 位置 | 檔名 |
|---|---|
| 首頁大圖 | `hero.jpg` |
| Signature | `petite-bouquet.jpg` `classic-bouquet.jpg` `premium-bouquet.jpg` `luxury-bouquet.jpg` |
| Tulip | `petite-tulips.jpg` `classic-tulip.jpg` `grand-tulips.jpg` |
| Rose | `roses-7.jpg` `roses-9.jpg` `roses-11.jpg` `roses-21.jpg` `roses-33.jpg` `roses-52.jpg` |
| Bloom Bucket | `bloom-bucket-classic.jpg` `bloom-bucket-grand.jpg` |
| 貓貓 | `cat-dollar.jpg` `cat-pound.jpg` `cat-meimei.jpg` `cat-yoyo.jpg` `cat-mimi.jpg` |
| Instagram | `insta-1.jpg` 至 `insta-6.jpg` |

## 用 GitHub Pages 上線
Settings → Pages → Source 揀 "Deploy from a branch"，Branch 揀 `main`、`/ (root)`，Save。
網址：https://pinkylieu2005-glitch.github.io/furfloral-website/
