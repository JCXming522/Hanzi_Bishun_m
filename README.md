# 漢字筆順

互動式漢字筆順工具：筆順動畫、逐筆示範、描寫練習、自訂筆順、匯出無限循環 GIF。

## 資料夾內容

| 檔案 | 用途 |
|---|---|
| `index.html` | 主程式（網頁本身） |
| `hanzi-writer.min.js` | 筆順動畫與描寫判斷的函式庫 |
| `gifenc.js` | 製作 GIF 的函式庫 |
| `d/0.json` ～ `d/63.json` | 約 9,500 字的筆畫資料（共約 30 MB，用到哪個字才載入哪一包） |
| `orders.json` | 你的自訂筆順（例如臺灣教育部筆順） |
| `glyphs.json` | 從教育部逐筆圖轉檔的字形（例如「龜」），會取代原本的筆畫資料 |
| `LICENSE-*.txt` | 授權文件，公開發布時請保留 |

## 在自己電腦上使用

**注意：直接雙擊 `index.html` 打不開字的資料**，因為瀏覽器不允許網頁從本機硬碟讀取資料檔。要在本機開一個小型網頁伺服器，以下兩種方法擇一：

**方法 A：VS Code（最簡單）**
1. 安裝 VS Code 與擴充套件「Live Server」。
2. 用 VS Code 開啟這個資料夾，在 `index.html` 上按右鍵 →「Open with Live Server」。

**方法 B：Python**
1. 在這個資料夾開啟「終端機」（Windows：資料夾網址列輸入 `cmd` 按 Enter）。
2. 輸入 `python -m http.server 8000`
3. 瀏覽器打開 `http://localhost:8000`

## 發布到 GitHub Pages（免費網址）

1. 到 https://github.com 註冊帳號並登入。
2. 右上角「+」→「New repository」，名稱例如 `hanzi-stroke-order`，選 **Public**，按「Create repository」。
3. 在新 repository 頁面點「uploading an existing file」，把**這個資料夾裡的所有檔案和 `d` 資料夾**一起拖進去（不要拖外層資料夾本身），按「Commit changes」。
   - 網頁上傳一次最多 100 個檔案；本工具約 70 個檔案，一次可以傳完。
4. 進入 repository 的「Settings」→ 左側「Pages」→ Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`，按「Save」。
5. 等一兩分鐘，網址會是：`https://你的帳號.github.io/hanzi-stroke-order/`

## 匯入教育部字形（上傳 SVG）

有些字（例如「龜」）原本的字形和教育部標準字體不同，光改順序改不過來。這時：

1. 到教育部「常用國字標準字體筆順學習網」，下載那個字的 SVG 字卡。
2. 只需要**最後一張**（例如 `9F9C_16.svg`，筆畫最多的那張）。
3. 在網頁按「⬆ 上傳 SVG」，選這個檔案。檔名裡的字碼會自動辨認是哪個字。
4. 檢查預覽的筆畫號碼和箭頭方向，按「儲存」。
5. 不要了可以按字下方的「移除匯入字形」。

## 更新自訂筆順與匯入字形

自訂筆順和匯入字形在網頁上修改後，只會存在**你這台電腦的這個瀏覽器**裡。要讓所有人看到：

1. 在網頁按「匯出自訂資料」，會下載 `orders.json`（自訂筆順）和 `glyphs.json`（匯入字形）。
2. 到 GitHub repository，上傳這兩個檔取代舊檔（Add file → Upload files）。
3. 等一兩分鐘，網站就會更新。

`orders.json` 的格式是「字：筆畫原始編號的新順序」，例如 `"帶": [0,2,3,4,1,5,6,7,8,9,10]`。

## 授權

- 筆畫資料：Make Me a Hanzi（以 Arphic Public License 發布，見 `LICENSE-data-ARPHICPL.txt`）
- Hanzi Writer：MIT License（見 `LICENSE-hanzi-writer.txt`）
- gifenc：MIT License（見 `LICENSE-gifenc.txt`）

筆順資料大多依中國大陸規範，少數字與臺灣教育部標準字體筆順不同，請用「自訂筆順」修正。
