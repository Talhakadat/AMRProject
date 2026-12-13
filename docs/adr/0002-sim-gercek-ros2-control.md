# ADR-0002: Sim ve gerçek arasındaki fark sadece ros2_control donanım eklentisinde

- **Durum:** Kabul edildi
- **Tarih:** 2026-12-13
- **Faz:** F2

## Bağlam
Robot önce Isaac Sim'de, sonra gerçek donanımda çalışacak. Simülasyonda doğrulanan her şeyin (odometri, EKF ayarı, Nav2 ayarı) gerçeğe **aynen** taşınması isteniyor. Simülasyon ile gerçek arasındaki kod farkı ne kadar büyükse, "simde çalışıyordu" sorunları o kadar artar.

## Seçenekler
1. **Isaac'ın kendi diferansiyel kontrolcüsü (OmniGraph "Differential Controller"):** `/cmd_vel`'i doğrudan Isaac dinler. Kurulumu kolay. Ancak gerçek robotta tamamen farklı bir kontrol yolu kullanılır; odometri farklı hesaplanır.
2. **ros2_control her yerde, donanım eklentisi değişir:**
   - `mock` → `mock_components/GenericSystem` (CI ve hızlı test)
   - `isaac` → `topic_based_ros2_control/TopicBasedSystem` (`/isaac_joint_commands` ↔ `/isaac_joint_states`)
   - `real` → `amr_hardware/AmrSystemHardware` (seri port / MCU)

## Karar
**Seçenek 2.** Donanım `hardware:=mock|isaac|real` launch argümanıyla seçilir; `ros2_control.xacro` buna göre eklentiyi yükler.

## Gerekçe
- `diff_drive_controller`, odometri hesabı, hız limitleri ve `cmd_vel_timeout` sim ile gerçekte **birebir aynı** kalır.
- ros2_control F2'de öğrenilir ve F13'e kadar her gün kullanılarak pekişir.
- `mock` modu, Isaac Sim açmadan hızlı geliştirme ve CI testi sağlar.

## Sonuçlar
- Isaac'taki eklem isimleri URDF'teki eklem isimleriyle **aynı** olmalı (`left_wheel_joint`, `right_wheel_joint`).
- Topic köprüsü küçük bir gecikme ekler; 50 Hz kontrol döngüsü için kabul edilebilir.
- `topic_based_ros2_control` apt'te yoksa GitHub'daki kaynağından workspace'e eklenip derlenir.
- **Yeniden değerlendir:** Isaac Sim, ros2_control için yerleşik ve daha düşük gecikmeli bir donanım arayüzü sunarsa.
