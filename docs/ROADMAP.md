# Yol Haritası

> Projenin pusulası. Her faz aynı döngüyü izler:
>
> **Öğren** (`playground/`) → **Entegre et** (`src/`) → **Doğrula** (Isaac Sim) → **Belgele** (`docs/journal/`)

---

## Bu dosya nasıl kullanılır?

1. **Dal aç.** `git switch -c faz/03-sensor-fuzyonu`
2. **Ayrı çalış.** "Ayrı çalışma" bölümündeki alıştırmaları `playground/<faz>/` altında yap. Orada ROS yok, sadece konu var (numpy, OpenCV, PCL...). Konuyu ROS'un karmaşıklığından ayırarak öğrenirsin.
3. **Sözleşmeye uy.** Her fazın bir **entegrasyon sözleşmesi** var: düğüm hangi topic'i dinler, ne yayınlar, hangi TF'i sağlar. Sözleşmeye uyduğun sürece içerisi tamamen senin. Sistemin geri kalanı sadece sözleşmeyi görür.
4. **Bitti kriterleri.** Hepsi ✔ olmadan bir sonraki faza geçme. Kriterler ölçülebilir yazıldı, "çalışıyor gibi" yetmez.
5. **Belgele ve birleştir.** `docs/journal/faz-XX.md` dosyasını doldur, `main`'e birleştir. Milestone sonunda etiketle: `git tag v0.2.0-M2`.

---

## Genel bakış

| Milestone | Fazlar | Sonunda robot... | Süre* |
|---|---|---|---|
| **M1 · Hareket** | F0 – F2 | Isaac Sim'de klavyeyle sürülüyor | ~5 hf |
| **M2 · Konum** | F3 – F4 | Nerede olduğunu biliyor, harita çıkarıyor | ~5–6 hf |
| **M3 · Otonomi** | F5 – F6 | Haritada hedefe kendi gidiyor | ~6 hf |
| **M4 · Algı** | F7 – F10 | Nesneleri görüyor, tanıyor, takip ediyor | ~9–11 hf |
| **M5 · Karar** | F11 – F12 | Görevini kendisi yönetiyor | ~5 hf |
| **M6 · Gerçek dünya** | F13 | Aynı yazılımla gerçek robotta çalışıyor | ~4–6 hf |

\* Haftada ~10–12 saat varsayımıyla. Toplam ≈ 34–39 hafta. Süreler tahmin; acele etme, bitti kriterleri süreden önemli.

```
F0 ▸ F1 ▸ F2 ━━ M1 ━━ F3 ▸ F4 ━━ M2 ━━ F5 ▸ F6 ━━ M3 ━━ F7 ▸ F8 ▸ F9 ▸ F10 ━━ M4 ━━ F11 ▸ F12 ━━ M5 ━━ F13 ━━ M6
                  ╰──────────── Donanım kulvarı (paralel, opsiyonel): parça seçimi · firmware · tezgâh testi ───────────╯
```

### Konu ↔ faz haritası

Kalın olanlar şu an zayıf olduğun konular. Her biri en az iki fazda geçiyor: ilkinde öğrenirsin, sonrakinde pekiştirirsin.

| Konu | Öğrenildiği faz | Tekrar kullanıldığı fazlar |
|---|---|---|
| **Kalman filtresi** | F3 | F10 (takip), F13 (gerçek sensör ayarı) |
| **SLAM** | F4 | F5 (AMCL), F12 |
| **Nav2** | F5 | F6, F11, F12 |
| Planlayıcılar | F6 | F11 |
| **OpenCV** | F7 | F9, F11 (docking) |
| PCL | F8 | F5 costmap'i, F9 (3B tespit) |
| **Nesne tespiti** | F9 | F10, F11 |
| **Nesne takibi** | F10 | F11 |
| **Behavior Tree** | F5 (okuma), F11 (yazma) | F12 |
| ros2_control | F2 | F13 |

---

## Final senaryo: her şeyin birleştiği yer

Depo ortamında robot:

1. Ortamın haritasını çıkarır ve kaydeder. *(F4)*
2. Kayıtlı haritada kendini konumlar, verilen devriye noktalarını gezer. *(F3, F5)*
3. Yoldaki statik ve dinamik engellerden kaçar. *(F6, F8)*
4. Kamerayla insanları ve paletleri tespit eder, insanları takip eder. Bir insan görürse devriyeyi bırakıp ona yaklaşır. *(F9, F10, F11)*
5. Batarya azalınca ArUco işaretli şarj istasyonuna yanaşır, dolunca devriyeye döner. *(F7, F11)*
6. Bunların hepsini önce Isaac Sim'de, sonra **sadece `hardware:=real` değiştirilerek** gerçek robotta yapar. *(F13)*

---

# M1 · Hareket

## F0 · Geliştirme ortamı
**Süre:** 1 hafta · **Dal:** `faz/00-ortam`

**Hedef:** Ubuntu 24.04, ROS 2 Jazzy ve Isaac Sim kurulu ve birbirleriyle konuşuyor. Workspace derleniyor.

**Ayrı çalışma** (ROS 2 temellerin zayıfsa)
- [ ] Node, topic, service, action, parameter, launch kavramları (resmi ROS 2 "Beginner" öğreticileri)
- [ ] QoS: `reliable` ve `best_effort` farkı; sensör verisinin neden `SensorDataQoS` ile geldiği
- [ ] TF2: `static_transform_publisher`, `tf2_echo`, `view_frames`

**Adımlar**
1. Ubuntu 24.04, NVIDIA sürücüsü ve Isaac Sim (5.x veya güncel sürüm). Önce Isaac Sim'in "compatibility checker" aracını çalıştır.
2. ROS 2 Jazzy Desktop, `ros-dev-tools`, `python3-colcon-common-extensions`.
3. Isaac Sim'de ROS 2 Bridge uzantısını etkinleştir; örnek bir sahnede `ros2 topic echo /clock` çalışmalı.
4. `src/` altındaki paket klasörleri şimdilik sadece README içeriyor. Her paketi **fazı geldiğinde** `ros2 pkg create --build-type <tip> <paket>` ile oluştur (tip, paketin README'sinde yazıyor).
5. `git init`, GitHub'a yükle. *(Opsiyonel)* GitHub Actions ile her push'ta `colcon build` + `colcon test`.

**Bitti kriterleri**
- [ ] `colcon build` uyarısız tamamlanıyor
- [ ] Isaac Sim çalışırken başka terminalde `/clock` görünüyor
- [ ] Isaac Sim'in hazır örnek ROS 2 sahnelerinden birinin kamera veya lidar verisi RViz'de görünüyor

---

## F1 · Robot modeli ve Isaac Sim sahnesi
**Süre:** 2 hafta · **Paketler:** `amr_description`, `amr_sim` · **Dal:** `faz/01-model-sim`

**Hedef:** Robotun URDF'i doğru, Isaac Sim'de fiziksel olarak duruyor ve tüm sensörler ROS 2'ye yayın yapıyor.

**Ayrı çalışma** (`playground/01_urdf_isaac/`)
- [ ] URDF/xacro: link, joint, inertial, collision. Neden doğru atalet değerleri fizik simülasyonunda kritik?
- [ ] REP-103 (birimler, eksenler) ve REP-105 (`map`, `odom`, `base_link` çerçeveleri)
- [ ] Isaac Sim temelleri: USD sahnesi, Stage, Articulation, Physics Material, OmniGraph
- [ ] Isaac Sim URDF Importer öğreticisi ve "ROS 2 Bridge" öğreticileri (Clock, Camera, RTX Lidar, TF, Joint State)

**Entegrasyon sözleşmesi**

| Yön | Topic / TF | Tip | Not |
|---|---|---|---|
| Isaac → ROS | `/clock` | `rosgraph_msgs/Clock` | Herkes `use_sim_time:=true` |
| Isaac → ROS | `/scan` | `sensor_msgs/LaserScan` | `frame_id: lidar_link`, 10 Hz |
| Isaac → ROS | `/imu/data` | `sensor_msgs/Imu` | `frame_id: imu_link`, ≥100 Hz |
| Isaac → ROS | `/camera/color/image_raw`, `/camera/color/camera_info` | `sensor_msgs/Image`, `CameraInfo` | `frame_id: camera_optical_frame` |
| Isaac → ROS | `/camera/depth/image_raw`, `/camera/depth/points` | `Image`, `PointCloud2` | Renkle hizalı derinlik |
| Isaac → ROS | `/isaac_joint_states` | `sensor_msgs/JointState` | F2'de ros2_control okur |
| ROS → Isaac | `/isaac_joint_commands` | `sensor_msgs/JointState` | F2'de ros2_control yazar |
| Isaac → ROS | `/ground_truth/odom` | `nav_msgs/Odometry` | **Sadece değerlendirme için.** TF yayınlamaz! |

**Adımlar**
1. `amr_description` paketini oluştur, `urdf/amr.urdf.xacro`'yu yaz: gövde, iki tahrik tekerleği, caster'lar, `lidar_link`, `imu_link`, `camera_link` ve `camera_optical_frame`. Ölçüleri kuracağın gerçek robota yakın seç; atalet (inertial) değerlerini unutma.
2. robot_state_publisher, joint_state_publisher_gui ve RViz'i başlatan bir `display.launch.py` yaz. `ros2 run tf2_tools view_frames` çıktısını `docs/journal`'a ekle.
3. URDF Importer ile Isaac'a aktar. Tekerleklere sürtünmeli, caster'lara sürtünmesiz fizik malzemesi ver.
4. Depo ortamı ve robotu tek sahnede kaydet: `amr_sim/scenes/warehouse_amr.usd`.
5. OmniGraph ile yukarıdaki tablodaki tüm yayınları kur (bkz. `src/amr_sim/README.md`).
6. RViz düzenini kaydet: `amr_bringup/rviz/amr.rviz`.

**Bitti kriterleri**
- [ ] Tablodaki her topic doğru `frame_id` ve frekansta (`ros2 topic hz`, `ros2 topic echo --once`)
- [ ] RViz'de lidar taraması Isaac'taki duvarlarla örtüşüyor, kamera görüntüsü doğru yönde
- [ ] Isaac Sim **robotun TF'ini yayınlamıyor**. TF'in tek sahibi `robot_state_publisher` ve odometri kaynağı.

**Tuzaklar:** Kamera optik çerçevesi (z ileri, x sağ, y aşağı). `use_sim_time` unutulursa TF "extrapolation into the future" hataları. Isaac sahne birimlerinin metre olduğunu doğrula.

---

## F2 · ros2_control ve teleop
**Süre:** 2 hafta · **Paketler:** `amr_control`, `amr_description` · **Dal:** `faz/02-ros2-control`

**Hedef:** Robot aynı kontrolcü yığınıyla hem `mock` hem `isaac` modunda sürülüyor. Değişen tek şey donanım eklentisi.

**Ayrı çalışma** (`playground/02_kinematics/`)
- [ ] Diferansiyel sürüş kinematiği: (v, ω) → (ω_sol, ω_sağ) ve tersi
- [ ] Odometri entegrasyonu: tekerlek hızlarından (x, y, θ) çıkar; Euler ve Runge-Kutta farkı
- [ ] ros2_control mimarisi: controller_manager, resource manager, hardware interface, state/command interface'ler. `ros2_control_demos` example_2'yi (diffbot) çalıştır, oku.

**Entegrasyon sözleşmesi**

| Yön | Topic | Tip | Not |
|---|---|---|---|
| Girdi | `/cmd_vel_teleop` | `geometry_msgs/TwistStamped` | twist_mux önceliği 100 |
| Girdi | `/cmd_vel_auto` | `geometry_msgs/TwistStamped` | Nav2 çıktısı, öncelik 10 (F5) |
| Girdi | `/e_stop` | `std_msgs/Bool` | `true` → her şey durur |
| Çıktı | `/diff_drive_controller/odom` | `nav_msgs/Odometry` | Tekerlek odometrisi |
| Çıktı | `/joint_states` | `sensor_msgs/JointState` | joint_state_broadcaster |
| Çıktı | TF `odom → base_footprint` | | F3'e kadar diff_drive_controller yayınlar |

**Adımlar**
1. Yazılacaklar: `amr_description`'a `ros2_control.xacro` (`hardware` argümanına göre `mock_components/GenericSystem` veya `topic_based_ros2_control/TopicBasedSystem`), `amr_control/config/` altına `controllers.yaml` ve `twist_mux.yaml`, `amr_bringup`'a ilk launch dosyası.
2. `hardware:=mock` ile başlat. `ros2 control list_controllers` ve `ros2 control list_hardware_interfaces` çıktılarını anla.
3. Sür: `ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p stamped:=true -r cmd_vel:=cmd_vel_teleop`
4. `hardware:=isaac`: `topic_based_ros2_control` üzerinden Isaac'taki eklemleri sür (bkz. ADR-0002).
5. Playground'daki kinematik kodunla `diff_drive_controller`'ın odometrisini karşılaştır.

**Bitti kriterleri**
- [ ] `mock` ve `isaac` modunda aynı komutla sürülüyor; sadece `hardware:=` değişti
- [ ] 2 m düz sürüşte tekerlek odometrisi ile `/ground_truth/odom` farkı < %5
- [ ] `/e_stop` true olunca robot duruyor; teleop, Nav2'yi geçersiz kılıyor

**Tuzaklar:** Jazzy'de `diff_drive_controller` **TwistStamped** bekler; stamped olmayan Twist sessizce yok sayılır. URDF'teki tekerlek yarıçapı ve ayrıklığı `controllers.yaml` ile birebir aynı olmalı.

> 🏁 **M1 tamam:** `git tag v0.1.0-M1`

---

# M2 · Konum

## F3 · Sensör füzyonu ve Kalman filtresi ⭐
**Süre:** 3 hafta · **Paket:** `amr_localization` · **Dal:** `faz/03-sensor-fuzyonu`

**Hedef:** Tekerlek odometrisi ve IMU'yu birleştiren, tek başına tekerlekten daha doğru bir `odom → base_footprint` tahmini. Önce hazır araçla (`robot_localization`), sonra **kendi yazdığın EKF ile**.

**Neden şimdi?** Tekerlekler kayar, enkoderler hata biriktirir. SLAM ve Nav2 iyi bir odometriye muhtaç; kötü odometri haritayı bozar.

**Ayrı çalışma** (`playground/03_kalman/`)
- [ ] Olasılık temelleri: Gauss dağılımı, kovaryans matrisi, Bayes kuralı
- [ ] **1B Kalman:** sabit hızlı araç, gürültülü konum ölçümü. `predict()` ve `update()` fonksiyonlarını elle yaz. Q ve R'yi değiştir, sonucu grafikle.
- [ ] **2B sabit hız modeli:** durum `[x, y, vx, vy]` (F10'da takip için tekrar kullanacaksın!)
- [ ] **EKF:** unicycle modeli, durum `[x, y, θ, v, ω]`. Jacobian `F`'yi kâğıt üzerinde türet. Ölçümler: tekerlek `(v, ω)`, IMU `ω`.
- [ ] Isaac'tan kaydettiğin bir rosbag'i (`rosbags` Python kütüphanesiyle) okuyup filtreni ROS'suz, offline çalıştır
- [ ] *(Opsiyonel)* UKF ile karşılaştır

**Kaynaklar:** Roger Labbe, *Kalman and Bayesian Filters in Python* (ücretsiz Jupyter kitabı, bölüm 1–11) · Thrun, *Probabilistic Robotics* bölüm 3 · `robot_localization` dokümantasyonu

**Entegrasyon sözleşmesi**

| Yön | Topic / TF | Tip |
|---|---|---|
| Girdi | `/diff_drive_controller/odom` | `nav_msgs/Odometry` |
| Girdi | `/imu/data` | `sensor_msgs/Imu` |
| Çıktı | `/odometry/filtered` | `nav_msgs/Odometry` |
| Çıktı | TF `odom → base_footprint` | **Tek sahibi EKF** |

**Adımlar**
1. `diff_drive_controller`'da `enable_odom_tf: false` yap; `odom → base_footprint` TF'ini artık EKF yayınlayacak.
2. robot_localization için `config/ekf.yaml` yaz; **her parametreyi anlayarak**.
3. Playground'daki EKF'ini aynı sözleşmeye uyan bir düğüme dönüştür. Matematik ROS'tan bağımsız bir modülde kalsın, düğüm sadece onu çağırsın.
4. Launch'a bir seçim argümanı ekle (ör. `estimator:=robot_localization|custom`) ve iki filtre arasında geçiş yap.
5. `evo` aracıyla karşılaştır: tekerlek odometrisi, robot_localization ve kendi EKF'in; hepsi `/ground_truth/odom`'a göre.
6. Isaac'ta tekerlek sürtünmesini düşür, kayma yarat; filtrenin farkını gözle.

**Bitti kriterleri**
- [ ] Aynı rosbag'de APE(EKF) < APE(tekerlek odometrisi); `evo` grafiği journal'da
- [ ] Kendi EKF'in robot_localization'a yakın sonuç veriyor (fark journal'da açıklanmış)
- [ ] `view_frames`'te `odom → base_footprint`'i tek bir düğüm yayınlıyor

**Tuzaklar:** Kovaryansları 0 bırakmak (filtre ölçüme sonsuz güvenir). IMU `frame_id` ve montaj TF'i. Aynı TF'i iki düğüm yayınlarsa robot RViz'de titrer. Simülasyonda kayma az, gerçekte çok; F13'te Q/R'yi yeniden ayarlayacaksın.

---

## F4 · SLAM ⭐
**Süre:** 2–3 hafta · **Paket:** `amr_slam` · **Dal:** `faz/04-slam`

**Hedef:** Depo ortamının tutarlı bir 2B haritası; kayıtlı haritada yeniden konumlanma.

**Ayrı çalışma** (`playground/04_slam/`)
- [ ] **Occupancy grid:** log-odds güncellemesi. Poz biliniyorken lidar ışınlarını Bresenham ile 2B grid'e işle.
- [ ] **Scan matching:** iki tarama arasında ICP'yi numpy ile uygula (Open3D ile doğrula)
- [ ] **Pose graph ve loop closure:** düğüm, kenar, optimizasyon fikri. slam_toolbox'ın Karto tabanlı yapısını oku.
- [ ] **Parçacık filtresi (MCL):** basit bir 2B parçacık filtresi yaz. AMCL'nin temeli bu.

**Kaynaklar:** *Probabilistic Robotics* bölüm 4, 8, 9 · Cyrill Stachniss SLAM dersleri (YouTube) · slam_toolbox README

**Entegrasyon sözleşmesi**

| Yön | Topic / TF | Tip |
|---|---|---|
| Girdi | `/scan` | `sensor_msgs/LaserScan` |
| Girdi | TF `odom → base_footprint` | F3'ten |
| Çıktı | `/map` | `nav_msgs/OccupancyGrid` |
| Çıktı | TF `map → odom` | slam_toolbox (haritalama) veya AMCL (F5) |

**Adımlar**
1. slam_toolbox'ı kendi parametre dosyanla haritalama (`online_async`) modunda başlat; depoyu teleop'la yavaşça gez.
2. Kaydet: slam_toolbox serialize (`.posegraph`) ve `ros2 run nav2_map_server map_saver_cli -f src/amr_slam/maps/warehouse` (`.pgm` + `.yaml`).
3. Parametre deneyleri: `resolution`, `minimum_travel_distance`, `do_loop_closing` açık/kapalı. Farkları ekran görüntüsüyle journal'a koy.
4. slam_toolbox'ın localization moduyla kayıtlı haritada yeniden konumlan.

**Bitti kriterleri**
- [ ] Depo haritası kayıtlı, duvarlar çift görünmüyor
- [ ] Başlangıca dönen bir turda loop closure haritayı düzeltiyor (önce/sonra görüntüsü)
- [ ] Yeniden başlatınca robot kayıtlı haritada kendini buluyor

**Tuzaklar:** "Message Filter dropping message" = TF zinciri eksik ya da zaman damgası uyumsuz. Çok hızlı dönüşler scan matching'i bozar. Lidar `frame_id`'si URDF ile aynı olmalı.

> 🏁 **M2 tamam:** `git tag v0.2.0-M2`

---

# M3 · Otonomi

## F5 · Nav2 temelleri ve Behavior Tree'ye giriş ⭐
**Süre:** 3 hafta · **Paket:** `amr_navigation` · **Dal:** `faz/05-nav2`

**Hedef:** RViz'den verilen hedefe çarpmadan gidiş, waypoint devriyesi ve Nav2'nin içinde dönen Behavior Tree'yi anlamak.

**Ayrı çalışma** (`playground/05_nav2_bt/`)
- [ ] Nav2 mimarisi: lifecycle düğümleri, `bt_navigator`, `planner_server`, `controller_server`, `behavior_server`, `smoother_server`, `velocity_smoother`, `collision_monitor`
- [ ] Costmap 2D: static, obstacle, voxel, inflation katmanları; maliyet değerleri ne anlama gelir?
- [ ] **Behavior Tree temelleri** (BT.CPP v4 öğreticileri, ROS'suz düz C++): tick, SUCCESS/FAILURE/RUNNING, Sequence, Fallback, Reactive, Decorator, Blackboard, port'lar
- [ ] Nav2'nin varsayılan `navigate_to_pose_w_replanning_and_recovery.xml` ağacını satır satır oku ve **kâğıda çiz**
- [ ] Groot2 kur, ağacı görselleştir

**Kaynaklar:** docs.nav2.org ("Concepts" ve "First-Time Robot Setup Guide") · behaviortree.dev öğreticileri · Nav2 "Tuning Guide"

**Entegrasyon sözleşmesi**

| Yön | Topic / Action | Tip |
|---|---|---|
| Girdi | `/map`, `/scan`, TF `map → odom → base_footprint` | |
| Girdi | `/perception/obstacles_cloud` *(F8'den sonra)* | `sensor_msgs/PointCloud2` |
| Çıktı | `/cmd_vel_auto` | `geometry_msgs/TwistStamped` (collision_monitor çıktısı) |
| Sunar | `/navigate_to_pose`, `/navigate_through_poses`, `/follow_waypoints` | `nav2_msgs/action/*` |

**Adımlar**
1. `cp /opt/ros/jazzy/share/nav2_bringup/params/nav2_params.yaml src/amr_navigation/config/`
2. Robotuna göre düzenle: `robot_base_frame: base_footprint`, footprint, hız/ivme limitleri, `enable_stamped_cmd_vel: true`, collision_monitor çıkışı `cmd_vel_auto`.
3. Nav2'yi kendi parametre dosyanla başlat; RViz'de "Nav2 Goal" ile hedef ver.
4. `follow_waypoints` ile 4 noktalık devriye.
5. Isaac'ta yola kutu koy; costmap güncellemesini ve yeniden planlamayı izle.

**Bitti kriterleri**
- [ ] 10 hedeften en az 9'una çarpmadan ulaşıyor
- [ ] Sonradan eklenen engelin etrafından dolaşıyor
- [ ] Nav2'nin varsayılan BT'sini kendi çizdiğin şemayla journal'da açıklayabiliyorsun

**Tuzaklar:** `inflation_radius` robot yarıçapından küçükse robot duvara sürtünür. `transform_tolerance` çok düşükse TF hataları çıkar. Footprint yanlışsa dar koridordan geçemez.

---

## F6 · Planlayıcılar derinlemesine
**Süre:** 3 hafta · **Paket:** `amr_planners` (C++ pluginlib) · **Dal:** `faz/06-planlayicilar`

**Hedef:** Global ve yerel planlayıcıları ölçerek karşılaştırmak ve Nav2'ye kendi planlayıcı eklentini yazmak.

**Ayrı çalışma** (`playground/06_planners/`)
- [ ] Grid üzerinde BFS → Dijkstra → **A*** (heuristiğin etkisi) → Theta*. Matplotlib ile animasyonlu görselleştir.
- [ ] Holonomik olmayan kısıtlar: Hybrid-A* ve State Lattice fikri
- [ ] Yerel planlayıcılar: **Pure Pursuit**'i diff-drive simülasyonunda yaz. DWA ve MPPI'nin fikrini oku.

**Kaynaklar:** Nav2 "Writing a New Planner Plugin" ve "Writing a New Controller Plugin" öğreticileri · PythonRobotics (Atsushi Sakai) · Nav2 Tuning Guide

**Entegrasyon sözleşmesi:** Nav2 eklenti arayüzleri. `nav2_core::GlobalPlanner` → `amr_planners::AStarPlanner`; `nav2_core::Controller` → `amr_planners::PurePursuitController`. Seçim sadece `nav2_params.yaml`'daki `plugin:` satırıyla yapılır.

**Adımlar**
1. Kombinasyonları dene: global (NavFn, Smac2D, SmacHybrid, ThetaStar) × yerel (DWB, RPP, MPPI).
2. **Benchmark:** aynı 5 başlangıç-hedef çifti → yol uzunluğu, planlama süresi, varış süresi, engele minimum mesafe. Sonuçları CSV ve grafik olarak kaydet.
3. Kendi A* eklentini yaz, Nav2'de seç.
4. *(Bonus)* Kendi Pure Pursuit kontrolcün.

**Bitti kriterleri**
- [ ] Benchmark tablosu ve seçtiğin kombinasyonun gerekçesi **ADR olarak** yazılmış (`docs/adr/0004-...`)
- [ ] Kendi A* eklentin Nav2 içinde hedefe götürüyor
- [ ] A* için birim testi var (`colcon test`)

**Tuzaklar:** Costmap maliyetleri (254 LETHAL, 253 INSCRIBED, 255 NO_INFORMATION). Dünya ↔ harita hücre dönüşümleri (`worldToMap`). Planlama iptal (cancel) kontrolü.

> 🏁 **M3 tamam:** `git tag v0.3.0-M3`

---

# M4 · Algı

## F7 · Görüntü işleme temelleri ve kamera ⭐
**Süre:** 2–3 hafta · **Paket:** `amr_vision` · **Dal:** `faz/07-opencv`

**Hedef:** Kamera modelini anlamak ve şarj istasyonundaki ArUco işaretinin 6B pozunu doğru ölçmek.

**Ayrı çalışma** (`playground/07_opencv/`)
- [ ] Renk uzayları (BGR/HSV), eşikleme, morfoloji, kontur, Canny
- [ ] Pinhole kamera modeli, iç parametre matrisi K, distorsiyon; satranç tahtasıyla kalibrasyon
- [ ] ArUco tespiti ve `solvePnP` ile poz; dönüşüm matrisleri, Rodrigues
- [ ] Derinlik görüntüsünden 3B noktaya geri izdüşüm: piksel (u, v) ve derinlik d → (X, Y, Z)

**Kaynaklar:** docs.opencv.org Python öğreticileri · *First Principles of Computer Vision* (YouTube) · ROS `camera_calibration` paketi

**Entegrasyon sözleşmesi**

| Yön | Topic | Tip |
|---|---|---|
| Girdi | `/camera/color/image_raw`, `/camera/color/camera_info` | `Image`, `CameraInfo` |
| Çıktı | `/perception/markers` | `geometry_msgs/PoseArray` (`camera_optical_frame`) |
| Çıktı | TF `camera_optical_frame → aruco_<id>` | |
| Çıktı | `/perception/debug_image` | `sensor_msgs/Image` |

**Bitti kriterleri**
- [ ] 2 m mesafede işaret pozu hatası < 3 cm ve < 3° (Isaac'taki gerçek pozla karşılaştır)
- [ ] Düğüm ≥ 15 Hz çalışıyor

**Tuzaklar:** `cv_bridge` kodlaması (bgr8/rgb8). Optik çerçevede z ileri bakar. Ubuntu 24.04'ün OpenCV'si 4.6: ArUco'da eski API (`cv2.aruco.detectMarkers`); 4.7+ sürümde `cv2.aruco.ArucoDetector`.

---

## F8 · Nokta bulutu işleme (PCL)
**Süre:** 2 hafta · **Paket:** `amr_pointcloud` (C++) · **Dal:** `faz/08-pcl`

**Hedef:** Derinlik kamerasından, lidarın göremediği engelleri çıkarıp costmap'e eklemek ve nesneleri kümelemek.

**Ayrı çalışma** (`playground/08_pcl/`; hızlı denemeler için Open3D, asıl iş için PCL C++)
- [ ] `PointCloud2` yapısı, organize ve organize olmayan bulutlar
- [ ] VoxelGrid (seyreltme), CropBox/PassThrough (ilgi bölgesi), StatisticalOutlierRemoval
- [ ] RANSAC ile zemin düzlemi ayırma
- [ ] KD-Tree ve Euclidean Cluster Extraction → küme başına sınırlayıcı kutu

**Kaynaklar:** pcl.readthedocs.io öğreticileri · Open3D öğreticileri

**Entegrasyon sözleşmesi**

| Yön | Topic | Tip |
|---|---|---|
| Girdi | `/camera/depth/points` | `sensor_msgs/PointCloud2` |
| Çıktı | `/perception/obstacles_cloud` | `PointCloud2` (zeminsiz; Nav2 costmap kaynağı) |
| Çıktı | `/perception/clusters` | `vision_msgs/Detection3DArray` |
| Çıktı | `/perception/clusters_markers` | `visualization_msgs/MarkerArray` |

**Bitti kriterleri**
- [ ] Pipeline kare başına < 33 ms (ölç, journal'a yaz)
- [ ] Lidar seviyesinin altındaki alçak bir kutu costmap'te görünüyor ve robot ondan kaçıyor
- [ ] Kümeler RViz'de doğru yerde kutu olarak görünüyor

---

## F9 · Nesne tespiti ⭐
**Süre:** 3 hafta · **Paket:** `amr_vision` · **Dal:** `faz/09-tespit`

**Hedef:** Kamera görüntüsünde insan ve paletleri tespit edip, derinlikle birleştirerek 3B konumlarını vermek.

**Ayrı çalışma** (`playground/09_detection/`)
- [ ] Klasik yöntemler: HSV renk tespiti, şablon eşleme. Sınırlarını kendi gözünle gör.
- [ ] Derin öğrenme: CNN temeli, tek aşamalı dedektörler (YOLO), IoU, NMS, precision/recall, mAP
- [ ] Hazır bir YOLO modelini çalıştır, ONNX'e aktar, ONNX Runtime veya OpenCV DNN ile çıkarım yap
- [ ] Isaac Sim **Replicator** ile etiketli sentetik veri üret, kendi sınıfların için ince ayar (fine-tune) yap

**Kaynaklar:** Ultralytics dokümantasyonu · Isaac Sim Replicator dokümantasyonu · Stanford CS231n ders notları

**Entegrasyon sözleşmesi**

| Yön | Topic | Tip |
|---|---|---|
| Girdi | `/camera/color/image_raw`, `/camera/depth/image_raw`, `/camera/color/camera_info` | |
| Çıktı | `/perception/detections_2d` | `vision_msgs/Detection2DArray` |
| Çıktı | `/perception/detections_3d` | `vision_msgs/Detection3DArray` (`map` çerçevesinde) |

**Bitti kriterleri**
- [ ] Isaac'tan ayrılmış test setinde sınıf başına precision/recall tablosu journal'da
- [ ] 3 m içindeki nesnelerde 3B konum hatası < 15 cm
- [ ] Düğüm GPU'da ≥ 15 FPS

**Tuzaklar:** Ultralytics AGPL-3.0 lisanslı; ticari bir hedefin varsa lisansı kontrol et. Renk ve derinlik görüntüsünün hizalı olması gerekir. Sentetikten gerçeğe geçişte başarım düşer (domain gap); bunu F13'te göreceksin.

---

## F10 · Nesne takibi ⭐
**Süre:** 2–3 hafta · **Paket:** `amr_tracking` · **Dal:** `faz/10-takip`

**Hedef:** Her nesneye kalıcı bir ID vermek; anlık kayıplarda bile konum ve hızını Kalman filtresiyle tahmin etmek.

**Ayrı çalışma** (`playground/10_tracking/`)
- [ ] F3'teki 2B sabit hız Kalman filtresini tek nesne takibinde tekrar kullan
- [ ] Veri ilişkilendirme: maliyet matrisi (Öklid / Mahalanobis), **Macar algoritması** (`scipy.optimize.linear_sum_assignment`), gating
- [ ] İz yaşam döngüsü: tentative → confirmed → lost → deleted
- [ ] SORT makalesini oku ve uygula; ByteTrack'in farkını anla
- [ ] Metrikler: MOTA, ID switch sayısı

**Kaynaklar:** Bewley ve ark., *Simple Online and Realtime Tracking* (2016) · ByteTrack makalesi · Labbe'nin kitabı (tekrar)

**Entegrasyon sözleşmesi**

| Yön | Topic | Tip |
|---|---|---|
| Girdi | `/perception/detections_3d` | `vision_msgs/Detection3DArray` (`map`) |
| Çıktı | `/perception/tracks` | `amr_interfaces/TrackedObjectArray` |
| Çıktı | `/perception/tracks_markers` | `visualization_msgs/MarkerArray` |

**Bitti kriterleri**
- [ ] İki insan çapraz geçtiğinde ID'ler karışmıyor (Isaac People Simulation ile test)
- [ ] Nesne ~1 s görünmez olduğunda iz korunuyor (sadece predict ile)
- [ ] Tahmin edilen hız gerçek hızın ±%20'si içinde

**Tuzaklar:** Robot hareket ederken takibi kamera çerçevesinde değil `map`/`odom`'da yap. Zaman damgası olarak mesajın `header.stamp`'ini kullan, `now()`'ı değil.

> 🏁 **M4 tamam:** `git tag v0.4.0-M4`

---

# M5 · Karar

## F11 · Behavior Tree ile görev katmanı ⭐
**Süre:** 3 hafta · **Paket:** `amr_behavior` (C++) · **Dal:** `faz/11-gorev-bt`

**Hedef:** Devriye, şarj ve nesneye yaklaşma davranışlarını öncelik ve kesme (preemption) mantığıyla yöneten görev ağacı.

**Ayrı çalışma** (`playground/11_behavior_trees/`)
- [ ] BT.CPP v4, ROS'suz: kendi Action/Condition düğümlerin, port'lar, blackboard, SubTree
- [ ] Asenkron aksiyonlar: `StatefulActionNode` (`onStart`/`onRunning`/`onHalted`). `halt()` neden kritik?
- [ ] `ReactiveFallback` ile kesme: düşük batarya devriyeyi nasıl keser?
- [ ] `behaviortree_ros2`: `RosActionNode` ve `RosTopicSubNode` ile ROS'a bağlanma
- [ ] BT ile durum makinesini (SMACH/FlexBE) karşılaştır: neden BT?

**Kaynaklar:** behaviortree.dev · Colledanchise & Ögren, *Behavior Trees in Robotics and AI* (ücretsiz) · Nav2 "Writing a New BT Plugin"

**Entegrasyon sözleşmesi**

| Yön | Arayüz | Tip |
|---|---|---|
| Girdi | `/battery_state` | `sensor_msgs/BatteryState` |
| Girdi | `/perception/tracks` | `amr_interfaces/TrackedObjectArray` |
| Çağırır | `/follow_waypoints`, `/navigate_to_pose` | `nav2_msgs/action/*` |
| Çağırır | `/dock_robot`, `/undock_robot` | `opennav_docking_msgs/action/*` |
| Çıktı | `/mission/status` | `amr_interfaces/MissionStatus` |

**Adımlar**
1. Görev ağacını önce kâğıtta ya da Groot2'de tasarla (çıkış noktası: `docs/ARCHITECTURE.md` §7), gereken düğüm listesini çıkar ve ağacı `amr_behavior/trees/` altına XML olarak kaydet.
2. Koşul düğümleri: `IsBatteryLow`, `IsObjectTracked`.
3. Aksiyon düğümleri: `FollowWaypoints`, `ApproachTrackedObject`, `DockRobot`, `UndockRobot`, `WaitForCharge`.
4. Docking: Nav2 docking server (`opennav_docking`). Dock pozunu F7'deki ArUco tespitinden besle.
5. Simülasyon için batarya: zamanla azalan, dock'tayken dolan basit bir `battery_sim` düğümü.
6. Groot2 ile canlı izle.

**Bitti kriterleri**
- [ ] Devriye sırasında batarya düşünce görev kesiliyor, robot şarja yanaşıyor, dolunca devriyeye dönüyor
- [ ] İnsan görülünce devriye kesiliyor, robot 1.5 m'ye kadar yaklaşıyor, insan gidince devriye sürüyor
- [ ] Mock action sunucularıyla en az 3 BT birim testi var

**Tuzaklar:** Görev BT'si ile Nav2'nin iç BT'sini karıştırma (bkz. ADR-0003). `halt()` edilmeyen asenkron aksiyonlar robotu "hayalet hedefe" sürer. Blackboard tip uyumsuzlukları çalışma anında patlar.

---

## F12 · Sistem entegrasyonu ve test
**Süre:** 2 hafta · **Dal:** `faz/12-entegrasyon`

**Hedef:** Final senaryonun Isaac Sim'de baştan sona, kesintisiz ve ölçülerek çalışması.

**Adımlar**
1. Final senaryoyu tek komutla çalıştır (aşağıda).
2. `launch_testing` ile entegrasyon testleri: "bringup sonrası 10 s içinde tüm kritik topic'ler yayında mı?"
3. Hata enjeksiyonu: kamera kesilirse? Lokalizasyon kaybolursa? Nav2 hedefe ulaşamazsa? Görev BT'si ne yapıyor?
4. Performans: CPU/GPU kullanımı, uçtan uca gecikme (`ros2 topic delay`), darboğaz analizi.
5. `rosbag2` ile senaryo kaydı; README'ye demo videosu.

Hedef: tüm sistemin tek bir bringup komutuyla, özellikler argümanlarla açılıp kapatılarak başlaması. Örnek bir tasarım:

```bash
ros2 launch amr_bringup bringup.launch.py hardware:=isaac \
  localization:=true navigation:=true perception:=true mission:=true
```

**Bitti kriterleri**
- [ ] 30 dakika kesintisiz görev; çarpışma yok
- [ ] Birim testleri: kinematik, KF, A*, takip ilişkilendirmesi, BT düğümleri
- [ ] Demo videosu ve `v1.0.0-sim` etiketi

> 🏁 **M5 tamam:** `git tag v1.0.0-sim`

---

# M6 · Gerçek dünya

## F13 · Gerçek donanıma geçiş (Sim2Real)
**Süre:** 4–6 hafta · **Paketler:** `amr_hardware`, `amr_bringup` · **Dal:** `faz/13-donanim`

**Hedef:** Aynı yazılım yığını, sadece `hardware:=real` farkıyla gerçek robotta çalışıyor.

**Ayrı çalışma** (`playground/13_hardware/`)
- [ ] Mikrodenetleyicide (ESP32/STM32) motor sürücü, enkoder okuma, PID hız kontrolü
- [ ] Seri haberleşme protokolü: paket yapısı, checksum, zaman aşımı. Alternatif: micro-ROS.
- [ ] ros2_control `SystemInterface` yaşam döngüsü: `on_init` → `on_configure` → `on_activate`; `read()`/`write()` döngüsünde neden bloklanmamak gerekir?
- [ ] Sensör sürücüleri: LiDAR, IMU, RGB-D kameranın ROS 2 paketleri
- [ ] Kalibrasyon: tekerlek parametreleri (UMBmark kare testi), IMU bias, kamera iç/dış parametreleri

**Entegrasyon sözleşmesi:** `ros2_control.xacro`'da `hardware:=real` → `amr_hardware/AmrSystemHardware`. **Üst katmanların hiçbiri değişmez.** Sensör sürücüleri F1'deki topic isimleriyle yayın yapar (gerekirse remap). Sim ve gerçek arasındaki farklar sadece `config/real/` altındaki override dosyalarında durur.

**Adımlar**
1. Tezgâh testi: tekerlekler havadayken `hardware:=real`.
2. `AmrSystemHardware` sınıfını (`hardware_interface::SystemInterface`) yaz: `read()` enkoderleri okur, `write()` tekerlek hız komutlarını MCU'ya gönderir. Önce loopback ile (komut = ölçüm) dene, sonra gerçek seri haberleşmeye geç.
3. Kalibrasyon ve `config/real/*.yaml` override'ları (EKF kovaryansları, Nav2 hız limitleri).
4. Güvenlik: donanımsal acil stop, yazılım watchdog'u (komut gelmezse dur), hız limitleri.
5. Aşamalı geçiş: teleop → EKF → SLAM → Nav2 → algı → görev. **Her adımda dur ve doğrula.**

**Bitti kriterleri**
- [ ] Sim'dekiyle aynı launch komutu, sadece `hardware:=real` farkıyla final senaryo çalışıyor
- [ ] Kalibrasyon sonrası UMBmark kare testinde odometri hatası < %2
- [ ] Komut kesildiğinde robot 0.5 s içinde duruyor
- [ ] `v1.0.0` etiketi 🎉

**Tuzaklar:** Sim2Real farkı (kayma, gecikme, sensör gürültüsü): F3'teki Q/R'yi yeniden ayarla. USB cihaz isimleri değişir; udev kuralı yaz. Motor gürültüsü IMU'yu bozabilir.

> **Paralel donanım kulvarı:** F2 bittikten sonra parça seçimi, mekanik montaj ve mikrodenetleyici yazılımı simülasyon fazlarıyla paralel yürüyebilir. Böylece F13'e geldiğinde iş sadece entegrasyona kalır.

---

## Sonrası (bonus fikirler)

- 3B / görsel SLAM: RTAB-Map, Isaac ROS Visual SLAM, nvblox
- Çoklu robot: Open-RMF ile filo yönetimi
- Pekiştirmeli öğrenme ile yerel planlama: Isaac Lab
- Uzaktan izleme paneli: Foxglove
- Semantik harita: tespit edilen nesneleri haritaya kalıcı olarak işlemek
