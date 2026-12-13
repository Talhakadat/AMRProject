# amr_slam · Haritalama ve konumlama

> slam_toolbox ayarları, launch dosyaları ve kaydedilen haritalar.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L2 · Durum kestirimi | F4 | `ament_cmake` (config + launch) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/scan`, TF `odom → base_footprint` |  |
| Yayınlar | `/map` | nav_msgs/OccupancyGrid |
| Yayınlar | TF `map → odom` |  |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `config/slam_mapping.yaml` | F4 | haritalama modu |
| `config/slam_localization.yaml` | F4 | kayıtlı haritada konumlama |
| `launch/slam.launch.py` | F4 |  |
| `maps/` | F4 | `.pgm` + `.yaml` (Nav2 için), `.posegraph` + `.data` (slam_toolbox için) |

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
