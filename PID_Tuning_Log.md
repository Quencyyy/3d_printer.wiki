# 溫度 PID 控制與 Log 記錄

## Serial Log 格式（Debug）

```cpp
Serial.print(now);
Serial.print(", ");
Serial.print(printer.currentTemp);
Serial.print(", ");
Serial.print(printer.setTemp);
Serial.print(", ");
Serial.print((int)pwm);
Serial.print(", ");
Serial.print(printer.heaterOn ? "ON" : "OFF");
Serial.print(", ");
Serial.print(printer.Kp);
Serial.print(", ");
Serial.print(printer.Ki);
Serial.print(", ");
Serial.print(printer.Kd);
Serial.print(", ");
Serial.print(error);
Serial.print(", ");
Serial.println(printer.lastOutput);
```

## 備註
- 可用於分析加熱穩定狀況
- 若出現 `SetTemp +15°C` 以上過衝，可觸發停熱機制
