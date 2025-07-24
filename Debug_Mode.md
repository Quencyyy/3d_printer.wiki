# DEBUG_INPUT 模式介紹


# 模擬模式（SIMULATE_HEATER / SIMULATE_GCODE_INPUT）

請依需求調整 `main.ino` 頂部 `#define` 區塊：

```cpp
#define SIMULATE_GCODE_INPUT   // 執行預設 G-code 測試序列
#define SIMULATE_HEATER        // 模擬加熱流程（不啟動 MOSFET）
```

- `SIMULATE_HEATER`：不管是否透過切片軟體操作，溫度會自動上升，便於跳過加熱等待。
- `SIMULATE_GCODE_INPUT`：內建一組測試 G-code 指令，會自動執行移動與擠出行為。
- 兩者可分開啟用或同時啟用。
- 若需測試進度條，建議搭配 `M290 E1000` 設定進度總量。

### 內建 G-code（SIMULATE_GCODE_INPUT）

```gcode
G90
G92 X0 Y0 Z0 E0
G1 X10 Y10 F1200
G1 Z2
M104 S200
M105
M400
```

---
