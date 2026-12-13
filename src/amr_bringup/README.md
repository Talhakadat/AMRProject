# amr_bringup · Sistemi başlatma

> Tüm sistemi tek noktadan başlatan launch dosyaları; sim ve gerçek robot farkları için config override'ları.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| Tümü | F2'den itibaren her fazda büyür | `ament_cmake` (launch + config) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Argüman | `hardware:=mock\|isaac\|real` | ADR-0002 |
| Argüman | özellik açma/kapama (ör. `localization`, `navigation`, `perception`, `mission`) | fazlar ilerledikçe eklenir |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `launch/bringup.launch.py` | F2+ |  |
| `rviz/amr.rviz` | F1 | RViz düzeni |
| `config/real/` | F13 | sadece gerçek robota özgü parametreler |

## Notlar

- `use_sim_time` tek yerden, buradan ayarlanır.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
