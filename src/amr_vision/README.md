# amr_vision · 2B görüntü işleme ve nesne tespiti

> OpenCV ile ArUco işaret tespiti ve derin öğrenme tabanlı nesne tespiti; derinlikle birleştirerek 3B konum.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L3 · Algılama | F7, F9 | `ament_python` | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/camera/color/image_raw`, `/camera/color/camera_info`, `/camera/depth/image_raw` |  |
| Yayınlar | `/perception/markers` | geometry_msgs/PoseArray (F7) |
| Yayınlar | `/perception/debug_image` | sensor_msgs/Image |
| Yayınlar | `/perception/detections_2d` | vision_msgs/Detection2DArray (F9) |
| Yayınlar | `/perception/detections_3d` | vision_msgs/Detection3DArray, `map` çerçevesinde (F9) |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `amr_vision/aruco_detector.py` | F7 |  |
| `amr_vision/object_detector.py` | F9 |  |
| `models/` | F9 | model dosyaları (git'e eklenmez) |
| `launch/vision.launch.py` | F7 |  |

## Notlar

- Ubuntu 24.04'teki OpenCV 4.6'da ArUco'nun eski API'si var.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
