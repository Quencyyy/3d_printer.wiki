# A4988 微步設定與接線說明

## Microstepping 對照表：

| MS1 | MS2 | MS3 | Microstep |
|-----|-----|-----|-----------|
| Low | Low | Low | Full Step |
| High| Low | Low | Half Step |
| Low | High| Low | Quarter   |
| High| High| Low | Eighth    |
| High| High| High| Sixteenth |

> 註：微步越精細，力矩越小，可能導致平台帶不動

## 注意事項：

- 發步進脈衝前，`ENABLE` 腳需拉 LOW（Arduino CNC Shield 預設 pin8）
- 結束後應拉回 HIGH
