# amr_tracking · Çoklu nesne takibi

> Tespitlere kalıcı ID verir; Kalman filtresiyle konum ve hız tahmin eder, anlık kayıplarda izi korur.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L3 · Algılama | F10 | `ament_python` | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/perception/detections_3d` | vision_msgs/Detection3DArray (`map`) |
| Yayınlar | `/perception/tracks` | amr_interfaces/TrackedObjectArray |
| Yayınlar | `/perception/tracks_markers` | visualization_msgs/MarkerArray |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `amr_tracking/kalman.py` | F10 | F3'teki sabit hız KF'nin yeniden kullanımı |
| `amr_tracking/association.py` | F10 | maliyet matrisi + Macar algoritması + gating |
| `amr_tracking/track.py` | F10 | iz yaşam döngüsü |
| `amr_tracking/tracker_node.py` | F10 | ince ROS sarmalayıcı |
| `test/` | F10 |  |

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
