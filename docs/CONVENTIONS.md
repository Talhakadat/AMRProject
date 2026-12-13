# Kurallar ve Gelenekler

Profesyonel projelerde kodun "kimin yazdığı belli olmayacak kadar" tutarlı olması beklenir. Bu proje boyunca aşağıdaki kurallara uyulur.

## İsimlendirme

| Öğe | Kural | Örnek |
|---|---|---|
| Paket | `amr_` öneki, snake_case | `amr_localization` |
| Düğüm | snake_case, ne yaptığını söyler | `aruco_detector` |
| Topic | snake_case; algı çıktıları `/perception/` altında | `/perception/tracks` |
| Çerçeve (frame) | REP-105; sensörler `<sensör>_link`, kameralar ayrıca `_optical_frame` | `lidar_link`, `camera_optical_frame` |
| Parametre | snake_case, birim gerekiyorsa sonda | `max_range_m`, `timeout_s` |
| C++ sınıfı | PascalCase | `AmrSystemHardware` |
| BT düğümü | PascalCase; koşullar `Is...`/`Has...` ile başlar | `IsBatteryLow`, `ApproachTrackedObject` |

## Birimler ve eksenler (REP-103)
- SI birimleri: metre, radyan, saniye, kilogram.
- x ileri, y sol, z yukarı. Açılar sağ el kuralına göre.
- Kamera optik çerçevesi: z ileri, x sağ, y aşağı.

## Parametreler
- Sabit değerler koda gömülmez; `config/*.yaml` dosyasında durur.
- Her düğüm `use_sim_time` parametresini destekler; bringup bunu tek yerden ayarlar.
- Sim ile gerçek arasındaki farklar sadece `amr_bringup/config/real/` altındaki override dosyalarında durur.

## Git iş akışı
- `main` her zaman derlenir ve çalışır.
- Her faz için ayrı dal: `faz/NN-kisa-ad` (ör. `faz/03-sensor-fuzyonu`).
- Commit mesajları [Conventional Commits](https://www.conventionalcommits.org/) biçiminde:
  - `feat(localization): kendi EKF düğümüne IMU güncellemesi eklendi`
  - `fix(control): tekerlek yarıçapı URDF ile eşitlendi`
  - `docs(journal): F3 sonuçları ve evo grafikleri`
- Milestone sonunda etiket: `v0.1.0-M1`, `v0.2.0-M2`, ..., `v1.0.0`.

## Kod stili
- **C++:** ROS 2 stil kılavuzu; `ament_clang_format`, `ament_cpplint`. C++17.
- **Python:** PEP 8; `ament_flake8` (veya `ruff`). Tip ipuçları kullan.
- Her `TODO` hangi fazda kapanacağını söyler: `# TODO(F3): ...`

## Test
- Saf algoritmalar (kinematik, Kalman filtresi, A*, veri ilişkilendirme) ROS'tan bağımsız bir modülde yazılır ve **birim testi** yapılır.
- ROS düğümü sadece bu modülü çağıran ince bir sarmalayıcıdır. Böylece algoritma playground'da da, testte de, düğümde de aynı kalır.

## Belgeleme
- Her faz sonunda `docs/journal/faz-NN.md` (şablon: `docs/journal/SABLON.md`).
- Bir alternatifi bilerek seçtiğinde (planlayıcı seçimi, filtre tipi...) bir **ADR** yaz: `docs/adr/NNNN-baslik.md`.
