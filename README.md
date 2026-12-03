# 《吃好一點》蕭御醫的五味食方指南｜食材五味查詢

依酸、苦、甘、辛、鹹查詢食材的主味與輔助味。整個網站只有一個檔案 `index.html`，資料直接讀取 Google 試算表的「食材資料庫」分頁。

---

## 一、讓試算表可以被網頁讀取（只需做一次）

1. 打開試算表「吃好一點 ZIS X 蕭醫師 食材資料庫」。
2. 上方選單：**檔案 → 共用 → 發布到網路**。
3. 「連結」分頁中：
   - 第一個下拉選單選 **食材資料庫**（不要選「整份文件」，其他分頁才不會被公開）
   - 第二個下拉選單選 **逗號分隔值 (.csv)**
4. 按 **發布**，再按確定。
5. 複製產生的網址，會長得像：
   `https://docs.google.com/spreadsheets/d/e/2PACX-……/pub?gid=1175654693&single=true&output=csv`
6. 展開下方「已發布的內容和設定」，確認 **「進行變更時自動重新發布」** 已勾選。

## 二、把網址填進 index.html

用任何文字編輯器（或直接在 GitHub 網頁上編輯）打開 `index.html`，搜尋 `SHEET_CSV_URL`，把網址貼在引號中間：

```js
const CONFIG = { SHEET_CSV_URL: "https://docs.google.com/spreadsheets/d/e/2PACX-……/pub?gid=1175654693&single=true&output=csv" };
```

存檔。

## 三、放上 GitHub Pages

1. 登入 [github.com](https://github.com)，右上角 **＋ → New repository**。
2. Repository name 填英文，例如 `eat-better-food`；選 **Public**（免費帳號的 GitHub Pages 需要公開 repo）。勾選 **Add a README file**，按 **Create repository**。
3. 進入 repo，按 **Add file → Upload files**，把 `index.html`（和這份 `README.md`）拖進去，按 **Commit changes**。
4. 到 repo 的 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**
5. 等 1～2 分鐘，重新整理 Settings → Pages，上方會出現網址：
   `https://你的帳號.github.io/eat-better-food/`

### （選用）使用自己的網域，例如 `food.tcmdecoded.com`

1. 到網域的 DNS 設定新增一筆 **CNAME**：名稱 `food`，值 `你的帳號.github.io`。
2. 回到 GitHub **Settings → Pages → Custom domain**，填 `food.tcmdecoded.com`，按 Save。
3. DNS 生效後（幾分鐘到幾小時），勾選 **Enforce HTTPS**。

## 四、之後怎麼更新

**只要改試算表就好，不用動 GitHub。** Google 發布的內容通常在 5 分鐘內同步，使用者重新整理頁面就會看到新資料。頁尾會顯示「資料即時讀取自試算表」。

試算表填寫規則：

| 欄位 | 規則 |
|---|---|
| 表頭名稱 | `Food ID`、`食材`、`類別`、`原型食物`、`自己煮`、`外食/即食`、`常見料理方式`、`常見味道` 不要改名；欄位順序可以調整，新欄位可以加 |
| 常見味道 | **第一個字是主味，後面是輔助味**。「甘酸」＝甘為主、酸為輔。只用 酸、苦、甘、辛、鹹 |
| 三種吃法 | 填 ✅、△ 或 ✕（網頁顯示為：可直接吃／去店裡買／自己煮，△ 顯示「看情況」） |
| 常見料理方式 | 用「、」分隔 |
| 重複的 Food ID | 會合併成一筆（例如標「索引」的列），類別合併顯示 |
| 空白列 | 自動略過 |

### 草稿不要公開？

在「食材資料庫」分頁加一欄 **`狀態`**。只要這欄存在，網頁就**只顯示狀態填「已發布」的食材**，其他（例如「草稿」「待審」）不會出現。

### 備用資料

`index.html` 內建一份備用資料（2026-12-03 版本），試算表讀不到時（例如網路問題、網址未填）會自動改用，頁尾會顯示「內建資料版本」。平常不需要更新它。

## 常見問題

- **頁面一直顯示「內建資料版本」**：檢查 `SHEET_CSV_URL` 是否貼對、網址結尾是 `output=csv`、試算表是否已「發布到網路」。
- **改了試算表但網頁沒變**：等 5 分鐘再重新整理；確認「進行變更時自動重新發布」有勾。
- **某個食材顯示「味道待補」**：該列「常見味道」沒有填 酸苦甘辛鹹 之中的字。
