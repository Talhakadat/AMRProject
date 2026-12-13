# ADR-0001: ROS 2 Jazzy, Ubuntu 24.04 ve Isaac Sim

- **Durum:** Kabul edildi
- **Tarih:** 2026-12-13
- **Faz:** F0

## Bağlam
Proje önce Isaac Sim'de geliştirilecek, sonra gerçek donanıma taşınacak. Nav2, ros2_control, slam_toolbox, robot_localization ve BT.CPP'nin olgun ve uyumlu sürümlerine ihtiyaç var. Proje ~9 ay sürecek; dağıtım bu süre boyunca desteklenmeli.

## Seçenekler
1. **Humble (Ubuntu 22.04):** Çok olgun ve kaynağı bol. Ancak destek süresi 2027'de bitiyor; bazı yeni özellikler (ör. Nav2 docking server, ros2_control yenilikleri) eski sürümlerde.
2. **Jazzy (Ubuntu 24.04, LTS, 2029'a kadar destekli):** Nav2, ros2_control ve docking server güncel; Isaac Sim'in resmi ROS 2 desteği var.
3. **Daha yeni LTS sürümü (Mayıs 2026):** En yeni paketler. Ancak Isaac Sim desteği ve topluluk kaynakları henüz oturmamış olabilir.
4. **Rolling:** Sürekli değişir; öğrenme projesi için fazla hareketli.

## Karar
**ROS 2 Jazzy + Ubuntu 24.04 + Isaac Sim'in Jazzy'yi destekleyen güncel sürümü.**

## Gerekçe
Uzun destek süresi, kaynak bolluğu ve Isaac Sim uyumluluğu arasında en iyi denge. Öğrenme sürecinde karşılaşılan hataların çözümünü internette bulma olasılığı yüksek.

## Sonuçlar
- Jazzy'ye özgü davranışlara dikkat: `diff_drive_controller` **TwistStamped** bekler; Nav2'de `enable_stamped_cmd_vel: true` gerekir.
- Ubuntu 24.04'ün OpenCV sürümü 4.6'dır; ArUco'nun yeni API'si (4.7+) yoktur.
- Isaac Sim NVIDIA RTX GPU ister. Geliştirme makinesi Linux + RTX olmalı; macOS'ta Isaac Sim çalışmaz.
- **Yeniden değerlendir:** Isaac Sim yeni LTS'i resmi olarak desteklediğinde ve proje F13'ü bitirdiğinde.
