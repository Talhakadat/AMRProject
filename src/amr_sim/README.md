# amr_sim · Isaac Sim tarafı

> Isaac Sim sahneleri (USD) ve Isaac içinde çalışan betikler. Isaac Sim ayrı bir uygulama olarak çalışır; bu paket sahneleri sürüm kontrolünde tutar.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L0 · Donanım (simülasyon) | F1, F2, F9, F11 | `ament_cmake` (sadece dosya kurulumu) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Yayınlar | `/clock`, `/scan`, `/imu/data`, `/camera/color/*`, `/camera/depth/*` | bkz. ARCHITECTURE §5 |
| Yayınlar | `/isaac_joint_states` | F2 |
| Dinler | `/isaac_joint_commands` | F2 |
| Yayınlar | `/ground_truth/odom` | sadece değerlendirme için; **TF yayınlamaz** |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `scenes/warehouse_amr.usd` | F1 | depo + robot + sensörler + OmniGraph |
| `scripts/` | F9 | Replicator ile sentetik veri üretimi |
| battery_sim düğümü | F11 | zamanla azalan, dock'ta dolan `/battery_state` |

## Notlar

- Isaac'ın "ROS2 Publish Transform Tree" düğümünü robot için kullanma. TF'in sahibi robot_state_publisher ve EKF'tir.
- Tahrik tekerleklerine sürtünmeli, caster'lara sürtünmesiz fizik malzemesi ver.
- Hız kontrolü için tekerlek eklem sürücülerinde stiffness = 0, damping > 0.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
