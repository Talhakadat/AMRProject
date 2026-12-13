# amr_pointcloud · Nokta bulutu işleme (PCL)

> Derinlik kamerası bulutundan zemini ayırır, lidarın göremediği engelleri costmap'e verir, nesneleri kümeler.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L3 · Algılama | F8 | `ament_cmake` (C++, PCL) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Dinler | `/camera/depth/points` | sensor_msgs/PointCloud2 |
| Yayınlar | `/perception/obstacles_cloud` | zeminsiz bulut → Nav2 costmap |
| Yayınlar | `/perception/clusters` | vision_msgs/Detection3DArray |
| Yayınlar | `/perception/clusters_markers` | visualization_msgs/MarkerArray |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `src/obstacle_extractor.cpp` | F8 | VoxelGrid → CropBox → RANSAC zemin → Euclidean kümeleme |
| `config/obstacle_extractor.yaml` | F8 |  |

## Notlar

- Her ara adımı ayrı bir debug topic'ine yayınla; RViz'de adım adım görmek öğrenmeyi hızlandırır.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
