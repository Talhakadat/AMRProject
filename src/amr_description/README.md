# amr_description · Robot modeli

> Robotun URDF/xacro tanımı ve ros2_control donanım seçimi. TF ağacının sabit kısmı buradan gelir.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| Ortak (tüm katmanlar) | F1, F2 | `ament_cmake` | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Sağlar | TF `base_footprint → base_link → {left_wheel_link, right_wheel_link, front/rear_caster_link, lidar_link, imu_link, camera_link → camera_optical_frame}` |  |
| Sağlar | Eklem isimleri: `left_wheel_joint`, `right_wheel_joint` | Isaac'taki isimlerle aynı olmalı |
| Argüman | `hardware:=mock\|isaac\|real` | ADR-0002 |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `urdf/amr.urdf.xacro` | F1 | gövde, tekerlekler, caster'lar, sensör çerçeveleri |
| `urdf/inertial_macros.xacro` | F1 | kutu / silindir / küre atalet makroları |
| `urdf/ros2_control.xacro` | F2 | `hardware` argümanına göre donanım eklentisi |
| `launch/display.launch.py` | F1 | modeli RViz'de inceleme |
| `meshes/` | opsiyonel | görsel modeller |

## Notlar

- Tekerlek yarıçapı ve tekerlekler arası mesafe `amr_control`'daki `controllers.yaml` ile birebir aynı olmalı.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
