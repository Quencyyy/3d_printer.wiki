# 📘 Minimal 3D Printer Wiki

本 Wiki 紀錄了本專案韌體的使用說明、測試紀錄與硬體細節，可協助後續維護與功能擴充。

---

## 📚 目錄

### 🧪 測試與開發筆記
- [[Motor_Parameters]]
- [[PID_Tuning_Log]]
- [[A4988_Setup]]
- [[Power_Supply]]
- [[ControlHeater_PID]]

### 🔧 控制與硬體配置
- [[Pin_Definitions]]
- [[Extruder_Setup]]
- [[Microstepping_Effect]]

### 📖 使用與除錯
- [[G-code_Behavior]]
- [[LCD_UI]]
- [[Button_Control]]

### 📎 附錄與連結
- [[External_Resources]]
- [[Debug_Mode]]

---

## 編譯需求

- Arduino IDE
- 支援板子：UNO / Nano / Mega 等，目前專案使用UNO，program storage space 占97%，使用NANO可能會不足空間
- 使用以下函式庫：
  - `LiquidCrystal_I2C`
  - `Bounce2`
  - `EEPROM`
  - `EnableInterrupt`

---