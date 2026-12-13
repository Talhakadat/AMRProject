# amr_behavior · Görev katmanı (Behavior Tree)

> Devriye, şarja gitme ve nesneye yaklaşma davranışlarını öncelik ve kesme mantığıyla yöneten görev ağacı. Nav2'yi action arayüzüyle çağırır (ADR-0003).

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L5 · Görev ve karar | F11 | `ament_cmake` (C++, BT.CPP v4) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/battery_state`, `/perception/tracks` |  |
| Çağırır | `/follow_waypoints`, `/navigate_to_pose`, `/dock_robot`, `/undock_robot` | action |
| Yayınlar | `/mission/status` | amr_interfaces/MissionStatus |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `trees/mission.xml` | F11 | görev ağacı |
| `src/nodes/` | F11 | `IsBatteryLow`, `IsObjectTracked`, `ApproachTrackedObject`, `WaitForCharge`... |
| `src/mission_manager.cpp` | F11 | ağacı yükleyip tick eden düğüm |
| `test/` | F11 | mock action sunucularıyla BT testleri |

## Notlar

- Başlangıç taslağı: `docs/ARCHITECTURE.md` §7.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
