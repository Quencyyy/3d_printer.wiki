# 🔧 controlHeater() 加熱控制邏輯強化整理

## 🧩 改版目的

- 加入加熱超時保護（timeout）
- 使用 rampRate（升溫速率）預防過衝
- 將 rampRate 納入 PID 控制公式中（可選）
- 優化 PWM 輸出限制與可讀性

---

## ✅ 核心強化內容

### 1. Overshoot 多次偵測

```cpp
static int overshootCount = 0;
if (printer.currentTemp > printer.setTemp + 15.0f) {
    overshootCount++;
    if (overshootCount >= 3) {
        analogWrite(heaterPin, 0);
        printer.setTemp = 0;
        printer.heaterOn = false;
        Serial.println("!! ERROR: Overshoot too high, heater disabled.");
        heatStart = 0;
        return;
    }
} else {
    overshootCount = 0;
}
```

### 2. 加熱超時保護（timeout）

```cpp
const unsigned long heatTimeout = 180000; // 3分鐘
if (now - heatStart > heatTimeout && abs(printer.currentTemp - printer.setTemp) > 3.0f) {
    analogWrite(heaterPin, 0);
    printer.setTemp = 0;
    printer.heaterOn = false;
    Serial.println("!! ERROR: Heating timeout, heater disabled.");
    heatStart = 0;
    return;
}
```

---

## ⚙️ PWM 輸出策略

### 3. rampRate 參與 maxOut 限制（已實作）

```cpp
if (deltaT > 20.0f) {
    maxOut = 255;
} else if (deltaT > 10.0f) {
    maxOut = 200;
} else if (deltaT > 3.0f) {
    maxOut = (rampRate > 1.0f) ? 80 : 120;
} else {
    maxOut = 80;
}
```

---

## 🧪 進階選項：rampRate 直接參與 PID 計算

> 可選擇性加入（若使用，請宣告 Kr 並初始化）

### 修改前：
```cpp
float output = Kp * error + Ki * integral + Kd * derivative;
```

### 修改後（加上 rampRate 權重）：
```cpp
float output = Kp * error + Ki * integral + Kd * derivative + Kr * rampRate;
```

### PrinterState 應加入：
```cpp
float Kr;  // 預設建議 0.2～0.5
```

---

## 💡 FAQ 快問快答

| 問題 | 解答 |
|------|------|
| 為何 timeout 設 3 分鐘？ | 多數小型熱端升溫可在 1～2 分鐘內完成，3 分鐘屬安全範圍 |
| rampRate 有兩層作用會打架嗎？ | 若同時參與 `maxOut` 與 PID 計算，會有疊加效果，但合理 |
| 哪個策略建議保留？ | 建議保留 maxOut 判斷，rampRate 加入 PID 可選擇性開啟 |

---

## ✅ 建議參數起始值

| 參數 | 初始值 | 備註 |
|------|--------|------|
| `Kp` | 20.0   | 比例增益 |
| `Ki` | 1.0    | 積分增益 |
| `Kd` | 50.0   | 微分增益 |
| `Kr` | 0.3    | rampRate 權重（如啟用）|

---

## 🧠 關鍵詞整理

- `heatStart`：加熱開始時間，用於 timeout 判斷
- `overshootCount`：過衝次數紀錄
- `rampRate`：每秒升溫速率
- `maxOut`：根據溫差與升溫速率調整的 PWM 限制
- `scaledOutput`：實際輸出 PWM 值
- `Kr`：rampRate 在 PID 公式中的權重

---

_此筆記由 ChatGPT 協助整理，如需自訂格式可進一步微調。_