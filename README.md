# hoyolab-checkin

透過 GitHub Actions 自動處理 HoYoLAB 的兩件事，結果都推到 Discord：

- **每日簽到**（`checkin.py`）：每天 00:10（台灣時間）幫每個帳號簽到指定的遊戲。
- **兌換碼通知**（`codes.py`）：每 6 小時檢查一次新兌換碼，附獎勵內容與官方兌換頁連結。

支援遊戲代碼：`gi` 原神、`hsr` 星穹鐵道、`zzz` 絕區零、`pp` 星布谷地。

## 設定

| 種類 | 名稱 | 內容 |
|---|---|---|
| Variable | `ACCOUNTS` | 帳號與遊戲清單，見下方 |
| Secret | `HOYOLAB_COOKIE`、`HOYOLAB_COOKIE_<後綴>` | 每個帳號一個，`ltoken_v2=...; ltuid_v2=...` |
| Secret | `DISCORD_WEBHOOK` | Discord 頻道的 webhook URL（可省略） |

取 cookie：登入 https://www.hoyolab.com → DevTools → Application → Cookies → `https://www.hoyolab.com` → 複製 `ltoken_v2` 與 `ltuid_v2` 的值。

### 帳號清單

`ACCOUNTS` 格式為 `名稱@SECRET後綴:遊戲;...`，未設定時預設 `main:gi,hsr`：

```sh
gh variable set ACCOUNTS -b 'player1@MAIN:gi,hsr;player2@ALT:gi,zzz'
```

名稱只用於簽到通知顯示。`@` 後面是 secret 後綴，省略時等於名稱大寫；後綴 `MAIN` 代表無後綴的 secret（`HOYOLAB_COOKIE`），其他後綴直接接在 secret 名稱後：

```sh
gh secret set HOYOLAB_COOKIE_ALT -b 'ltoken_v2=...; ltuid_v2=...'
```

新帳號的 secret 名稱也要加進 `.github/workflows/checkin.yml` 的 `env` 區塊（GitHub 不允許一次傳入全部 secrets）。

## 每日簽到

各帳號的結果合併在同一則 Discord 訊息，以帳號名稱分段。

手動執行：

```sh
gh workflow run checkin.yml
```

或本機：

```sh
HOYOLAB_COOKIE='ltoken_v2=...; ltuid_v2=...' python3 checkin.py
```

常見狀況：

- `Cookie 失效`：重新登入 HoYoLAB 取新 cookie，`gh secret set HOYOLAB_COOKIE`。
- `被圖形驗證擋下`：到 HoYoLAB 網頁手動簽到一次，通常之後就恢復。

## 兌換碼通知

從社群維護的兌換碼清單（ennead.cc、seria.moe）抓 `ACCOUNTS` 裡出現過的遊戲的有效碼，發現新碼就通知，以遊戲分段、不分帳號。點開連結登入後即可兌換，不需要任何 HoYoLAB cookie。

已通知過的碼記在 `codes.json`，由 workflow 自動 commit。

手動執行：

```sh
gh workflow run codes.yml
```
