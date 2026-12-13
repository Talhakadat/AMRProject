# amr_control · Kontrol katmanı

> ros2_control kontrolcü ayarları ve hız komut zinciri (öncelik ve acil stop).

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L1 · Kontrol | F2 | `ament_cmake` (sadece config) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/cmd_vel_teleop` · `/cmd_vel_auto` · `/e_stop` | TwistStamped · TwistStamped · Bool |
| Yayınlar | `/diff_drive_controller/odom`, `/joint_states` |  |
| Yayınlar | TF `odom → base_footprint` | F3'e kadar; sonra EKF devralır |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `config/controllers.yaml` | F2 | `diff_drive_controller`, `joint_state_broadcaster`, 50 Hz |
| `config/twist_mux.yaml` | F2 | teleop > Nav2 önceliği, `/e_stop` kilidi |

## Notlar

- Jazzy'de `diff_drive_controller` **TwistStamped** bekler.
- Kovaryansları 0 bırakma; F3'te EKF bunları kullanacak.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
