# BitBee Agent-to-Agent 卡片 Demo

使用者在 Muse 說「連接 BitBee」，授權後任務、蜂巢、LINE 領獎與邀請好友卡片依序跳出來；MCP 負責工具與資料，卡片由 Muse 端呈現，每一則發布、送出與兌換都等使用者逐項確認。

## 狀態
- 假資料 Demo，尚未連接 BitBee 後端、未接真的 LINE。
- 第一次連接需走 BitBee 登入（LINE／Google）加授權；連接後說一句話即可跳卡。
- 通知：Muse 每天查詢一次新任務與入帳，有才跳卡。
- Human ID／Bingo／Agent ID／新錢包提領屬提案，先不做。

## 規則摘要
- 任務類型：社群（追蹤／分享）AI 審核 Muse 可執行；問卷可預填確認；看影片人工；下載 App 目前無此任務。後台以「是否讓 Muse 執行」控制前台顯示。
- 自選獎勵：兩階段任務 AI 初審通過先選 BTC／Honey，複審通過入帳；單階段直接選。7 天未選用預設。
- Honey：100 Honey＝10 LINE POINTS，最低 100、單次最多 300、無時效。
- 邀請：好友完成首個任務 +30 Honey，之後 10% 分潤。
- BTC／USDT 提領尚未開放／調整中。

## 使用
直接開啟 `index.html` 即可操作。側欄含卡片↔MCP 對照與工具清單。
