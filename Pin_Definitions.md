# Arduino 腳位與 CNC Shield 接法

| 名稱         | 預設腳位 | 說明                        |
|--------------|-----------|-----------------------------|
| X_STEP_PIN   | 2         |                            |
| X_DIR_PIN    | 5         |                            |
| Y_STEP_PIN   | 3         |                            |
| Y_DIR_PIN    | 6         |                            |
| Z_STEP_PIN   | 4         |                            |
| Z_DIR_PIN    | 7         |                            |
| ENABLE_PIN   | 8         | 共用使能腳位（LOW 啟動）    |
| E_STEP_PIN   | 13        | 擠出馬達 STEP 腳            |
| E_DIR_PIN    | 12        | 擠出馬達 DIR 腳             |

- 限位開關接 A0/A1/A2
- LCD 為 I2C，需額外接 SDA/SCL
