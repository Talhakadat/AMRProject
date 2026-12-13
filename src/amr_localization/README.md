# amr_localization · Sensör füzyonu (EKF)

> Tekerlek odometrisi ve IMU'yu birleştirerek pürüzsüz bir `odom → base_footprint` tahmini üretir. Önce robot_localization, sonra kendi EKF'in.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L2 · Durum kestirimi | F3 | `ament_python` | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/diff_drive_controller/odom` | nav_msgs/Odometry |
| Dinler | `/imu/data` | sensor_msgs/Imu |
| Yayınlar | `/odometry/filtered` | nav_msgs/Odometry |
| Yayınlar | TF `odom → base_footprint` | **tek sahibi** |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `config/ekf.yaml` | F3 | robot_localization ayarları |
| `amr_localization/ekf.py` | F3 | ROS'tan bağımsız EKF matematiği (playground'dan taşınır) |
| `amr_localization/ekf_node.py` | F3 | ince ROS sarmalayıcı |
| `launch/localization.launch.py` | F3 | `robot_localization` / kendi EKF'in seçimi |
| `test/test_ekf.py` | F3 | birim testleri |

## Notlar

- Değerlendirme: `evo` ile `/ground_truth/odom`'a göre APE karşılaştırması.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
