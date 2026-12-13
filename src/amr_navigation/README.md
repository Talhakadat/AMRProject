# amr_navigation · Nav2 yapılandırması

> Nav2'nin parametreleri ve launch dosyası. Kendi planlayıcı eklentilerin `amr_planners`'ta, burada sadece seçilirler.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L4 · Navigasyon | F5, F6 | `ament_cmake` (config + launch) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/map`, `/scan`, TF `map → odom → base_footprint` |  |
| Dinler | `/perception/obstacles_cloud` | F8'den sonra costmap kaynağı |
| Yayınlar | `/cmd_vel_auto` | collision_monitor çıktısı |
| Sunar | `/navigate_to_pose`, `/navigate_through_poses`, `/follow_waypoints` | action |
| Sunar | `/dock_robot`, `/undock_robot` | F11, docking_server |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `config/nav2_params.yaml` | F5 | `nav2_bringup`'tan kopyalanıp robota uyarlanır |
| `launch/navigation.launch.py` | F5 |  |
| `behavior_trees/` | opsiyonel | Nav2'nin ağacı özelleştirilirse (ADR-0003) |

## Notlar

- `nav2_params.yaml`'ı ezberden değil, her parametreyi Nav2 dokümantasyonundan okuyarak düzenle.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
