# amr_hardware · Gerçek robot donanım arayüzü

> ros2_control ile mikrodenetleyici arasındaki köprü. Sim ile gerçek arasında değişen tek parça (ADR-0002).

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L0 · Donanım | F13 | `ament_cmake` (C++, pluginlib) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Uygular | `hardware_interface::SystemInterface` | eklenti adı: `amr_hardware/AmrSystemHardware` |
| Komut | `left_wheel_joint/velocity`, `right_wheel_joint/velocity` | rad/s |
| Durum | `*_wheel_joint/position`, `*_wheel_joint/velocity` | rad, rad/s |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `include/amr_hardware/amr_system_hardware.hpp` | F13 |  |
| `src/amr_system_hardware.cpp` | F13 | `on_init`, `on_configure`, `on_activate`, `read()`, `write()` |
| `amr_hardware.xml` | F13 | pluginlib eklenti tanımı |

## Notlar

- `read()` ve `write()` gerçek zamanlı döngüde çağrılır: bloklama ve bellek ayırma yapma.
- Komut kesilirse motorları durduran bir watchdog'u MCU tarafında da kur.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
