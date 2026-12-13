# amr_interfaces · Projeye özel mesaj tanımları

> Diğer paketlerin ortak kullandığı mesajlar. Hiçbir pakete bağımlı değildir; döngüsel bağımlılığı bu önler.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| Ortak | F10, F11 | `ament_cmake` (rosidl) | ⬜ Henüz oluşturulmadı |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `msg/TrackedObject.msg` | F10 | id, class_name, confidence, pose (kovaryanslı), velocity, size, iz durumu |
| `msg/TrackedObjectArray.msg` | F10 | header + TrackedObject[] |
| `msg/MissionStatus.msg` | F11 | görev durumu, aktif davranış, batarya yüzdesi |

## Notlar

- Yeni mesaj tanımlamadan önce standart paketlere bak: `vision_msgs`, `nav2_msgs`, `sensor_msgs`. Sadece karşılığı yoksa kendi mesajını tanımla.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
