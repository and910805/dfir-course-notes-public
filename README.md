# 資安課程筆記｜從伺服器加固到 Windows 日誌鑑識

看到一則登入告警，哪些紀錄能支持你的判斷？這七篇筆記分成基礎單元和延伸案例。初學者可以先認識系統組態，再跟著一條事件時間線練習區分「看到的事實」與「還要確認的推論」。

## 基礎單元

| 單元 | 閱讀重點 |
| --- | --- |
| [01　伺服器組態與安全強化](01-server-hardening.md) | 透過 SafePay 案例認識五項常見組態缺口，了解單機防禦的限制。 |
| [02　事件路徑調查](02-incident-investigation.md) | 從告警往前查起點、往後查影響，搭配 Windows 事件查表。 |
| [03　鑑識工具與日誌演練](03-forensic-tools-lab.md) | 對照不同工具的用途、匿名案例時間線與應變順序。 |

讀完第三單元，可以接著看[ Windows 多主機鑑識演練](https://github.com/and910805/incident-response-lab-notes/blob/mainer/labs/01-windows-multi-host.md)。在這個課堂情境裡，請試著回答「共享權限檢查紀錄足以證明檔案曾被複製嗎？」再用[證據工作表](https://github.com/and910805/incident-response-lab-notes/blob/mainer/reference/evidence-worksheet.md)記下依據和缺口。

## 延伸案例

- [幣安熱錢包與出金調查](04-binance-hot-wallet.md)　對照鏈上交易、出金稽核與執法追討。
- [Bybit 多簽與交易驗證](05-bybit-signing.md)　比較簽署畫面、實際交易內容與最終結果。
- [Volt Typhoon](04-volt-typhoon.md) 與 [SolarWinds](05-solarwinds-identity.md)　閱讀其他事件的調查筆記。
