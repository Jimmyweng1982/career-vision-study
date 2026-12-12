# 研究參與邀請說明頁

國立陽明交通大學管理科學系職涯研究的招募說明網頁。靜態網頁，用 GitHub Pages 發佈。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 網頁本體，樣式都寫在檔案裡，沒有其他相依檔 |
| `og.png` | 貼到 LINE、Facebook、LinkedIn 時顯示的預覽圖（1200×630） |

## 上線前要補的內容

`index.html` 裡黃色虛線框（class 是 `todo`）與按鈕都還是待補狀態：

1. 研究平台網址：兩個 `class="cta pending"` 的按鈕，補上 `href` 並拿掉 `pending` 與 `aria-disabled`。
2. 計畫聯絡人的聯絡方式。
3. 倫理審查核可字樣與版本日期。
4. 拿掉頁首的草稿提示（`<div class="draft">` 整段）。

## 上線步驟

倫理審查核可、上面四項都補齊之後再做。

1. repo 的 Settings → General → 最下方 Danger Zone → Change repository visibility → 改成 Public。
2. Settings → Pages → Build and deployment 的 Source 選 Deploy from a branch → Branch 選 `main`、資料夾選 `/(root)` → Save。
3. 等一到兩分鐘，網址是 `https://jimmyweng1982.github.io/career-vision-study/`。

repo 改名的話，`index.html` 開頭 `og:url` 與 `og:image` 兩行的網址要跟著改。

轉載請勿修改內容。
