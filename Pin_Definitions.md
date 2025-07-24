# 腳位對應表（CNC Shield 預設 vs 本專案實際）

| 功能       | CNC 預設腳位   | 目前使用腳位       | 備註說明                        |
|:-----------|:---------------|:-------------------|:--------------------------------|
| X.STEP     | D2             | D2                 | X 軸步進                        |
| X.DIR      | D5             | D5                 | X 軸方向                        |
| Y.STEP     | D3             | D3                 | Y 軸步進                        |
| Y.DIR      | D6             | D6                 | Y 軸方向                        |
| Z.STEP     | D4             | D4                 | Z 軸步進                        |
| Z.DIR      | D7             | D7                 | Z 軸方向                        |
| EN         | D8             | D8                 | 馬達啟用（共用）                |
| E.STEP     | 未接           | D12（右側 SpnEn）  | 擠出步進（需跳線）              |
| E.DIR      | 未接           | D13（右側 SpnDir） | 擠出方向（需跳線）              |
| Heater     | 未定義         | D10                | 加熱器 PWM 輸出                 |
| Thermistor | 未定義         | A3                 | 熱敏電阻（原 Cooler）           |
| Buzzer     | 未定義         | D9                 | 蜂鳴器（與 X 限位衝突，已調整） |
| Button     | 未定義         | D11（原 Z 限位）   | 單鍵控制                        |
| X限位      | D9        | A0                 | 因 D9 被用作 Buzzer，改接 A0    |
| Y限位      | D10       | A1                 | 因 D10 用於 Heater，改接 A1     |
| Z限位      | D11       | A2                 | 因 D11 用於 Button，改接 A2     |
| LCD SDA    | A4             | A4                 | I2C LCD                         |
| LCD SCL    | A5             | A5                 | I2C LCD                         |
---

## 備註說明：

- D12 / D13 為 CNC Shield 右側 SpnEn / SpnDir 腳位，請以跳線接至 E 軸馬達座。
- 熱敏電阻接 A3（Cooler 腳位），加熱器 PWM 設於 D10。
- 限位開關原建議接 D9–D11，但為保留 PWM 腳位，本專案改接 A0–A2。
- 按鈕功能使用 D11（原 Z 限位位置）。
- LCD 使用 I2C（A4 = SDA, A5 = SCL）。
