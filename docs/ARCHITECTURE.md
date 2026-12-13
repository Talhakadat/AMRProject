# Mimari

Bu belge sistemin **nasıl bölündüğünü**, **parçaların nasıl konuştuğunu** ve **hangi kararların neden alındığını** anlatır. Kararların gerekçeleri `docs/adr/` altındadır.

---

## 1. Katmanlı mimari

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ L5  GÖREV VE KARAR                           amr_behavior                    │
│     BT.CPP v4 görev ağacı: devriye · şarja git · nesneye yaklaş              │
│     "NE yapılacak?"  →  Nav2'ye hedef (action) gönderir                      │
├──────────────────────────────────────────────────────────────────────────────┤
│ L4  NAVİGASYON (Nav2)                        amr_navigation · amr_planners   │
│     bt_navigator ─▶ planner_server (global yol: A*, Smac...)                 │
│                  ─▶ controller_server (yerel: DWB, RPP, MPPI...)             │
│                  ─▶ behavior_server (spin, backup, wait) · docking_server    │
│     costmap_2d: static + obstacle + voxel + inflation katmanları             │
├──────────────────────────────────────┬───────────────────────────────────────┤
│ L3  ALGILAMA                         │ L2  DURUM KESTİRİMİ                   │
│     amr_vision     OpenCV, ArUco,    │     amr_localization  EKF             │
│                    YOLO              │         → TF odom → base_footprint    │
│     amr_pointcloud PCL kümeleme      │     amr_slam          slam_toolbox    │
│     amr_tracking   Kalman + Macar    │         → /map, TF map → odom         │
├──────────────────────────────────────┴───────────────────────────────────────┤
│ L1  KONTROL (ros2_control)                   amr_control                     │
│     twist_mux ─▶ diff_drive_controller · joint_state_broadcaster             │
│     (v, ω) → tekerlek hızları   |   tekerlek konumları → odometri            │
├──────────────────────────────────────────────────────────────────────────────┤
│ L0  DONANIM SOYUTLAMA   ◀ tek değişen yer    amr_hardware                    │
│     hardware:=mock          hardware:=isaac              hardware:=real      │
├──────────────────────┬──────────────────────────────┬────────────────────────┤
│ mock_components      │ topic_based_ros2_control     │ AmrSystemHardware      │
│ (CI, hızlı test)     │   ⇅ /isaac_joint_*           │  ⇅ seri port, micro-ROS│
│                      │ ISAAC SIM  (amr_sim)         │ GERÇEK ROBOT           │
│                      │ fizik + sensör simülasyonu   │ motor sürücü, enkoder  │
└──────────────────────┴──────────────────────────────┴────────────────────────┘
      ▲ BİLGİ yukarı akar:  sensör → durum → algı → karar
      ▼ KOMUT aşağı akar:   görev → hedef → yol → hız → tekerlek
```

### Katmanların sırası hakkında bir düzeltme

İlk taslakta "en üstte BT, en altta plannerlar" fikri vardı. **BT'nin en üstte olması doğru.** Ancak planlayıcılar en altta değil, **ortada (L4), Nav2'nin içinde** durur. En altta donanım soyutlaması (ros2_control) var. Kural basit:

- Üst katman **ne** yapılacağına karar verir: "şarj istasyonuna git".
- Alt katman **nasıl** yapılacağını çözer: "şu yoldan git" → "şu hızla dön" → "sol tekerleğe 3.2 rad/s".
- Her katman, bir alttakini **arayüzü üzerinden** kullanır ve içini bilmez. Görev BT'si A* mı MPPI mı kullanıldığını bilmez; sadece `NavigateToPose` çağırır.

### Sensör verisi ros2_control'den geçmez

ros2_control sadece **eyleyicileri** (tekerlek motorları) ve **eklem durumlarını** (enkoderler) yönetir. LiDAR, IMU ve kamera verisi doğrudan topic olarak L2/L3'e gider:

- Isaac Sim'de: OmniGraph `/scan`, `/imu/data`, `/camera/*` yayınlar.
- Gerçek robotta: sürücü paketleri (lidar, IMU, kamera sürücüleri) **aynı topic isimleriyle** yayınlar.

Böylece sim ile gerçek arasında üst katmanlar **hiç değişmez**.

---

## 2. Veri akışı (düğüm grafiği)

```mermaid
flowchart TB
  subgraph L5["L5 · Görev"]
    MM["mission_manager<br/>BT.CPP v4"]
  end
  subgraph L4["L4 · Navigasyon (Nav2)"]
    BTN[bt_navigator]
    PS[planner_server]
    CS[controller_server]
    BS[behavior_server]
    DS[docking_server]
    VS[velocity_smoother]
    CM[collision_monitor]
  end
  subgraph L3["L3 · Algılama"]
    AR[aruco_detector]
    OD[object_detector]
    PC[obstacle_extractor]
    TR[tracker]
  end
  subgraph L2["L2 · Durum kestirimi"]
    EKF[ekf_filter_node]
    SLAM["slam_toolbox / amcl"]
  end
  subgraph L1["L1 · Kontrol (ros2_control)"]
    MUX[twist_mux]
    DDC[diff_drive_controller]
    JSB[joint_state_broadcaster]
  end
  subgraph L0["L0 · Donanım"]
    HW{{"hardware:=<br/>mock / isaac / real"}}
    SENS["Sensörler<br/>LiDAR · IMU · RGB-D"]
  end

  MM -- "FollowWaypoints<br/>NavigateToPose" --> BTN
  MM -- "DockRobot" --> DS
  TR -- "/perception/tracks" --> MM
  AR -- "/perception/markers" --> DS
  BTN --> PS & CS & BS
  CS -- "cmd_vel_nav" --> VS -- "cmd_vel_smoothed" --> CM
  CM -- "/cmd_vel_auto" --> MUX
  MUX -- "/cmd_vel" --> DDC -- "tekerlek hızı" --> HW
  HW -- "tekerlek konum/hız" --> JSB
  DDC -- "/diff_drive_controller/odom" --> EKF
  SENS -- "/imu/data" --> EKF
  SENS -- "/scan" --> SLAM
  SENS -- "/camera/*" --> AR & OD & PC
  OD -- "/perception/detections_3d" --> TR
  PC -- "/perception/obstacles_cloud" --> CS
  EKF -- "TF odom→base_footprint" --> SLAM
  SLAM -- "/map · TF map→odom" --> PS
```

---

## 3. Sim ↔ gerçek geçişi

Tek bir launch argümanı, `ros2_control.xacro` içinde hangi donanım eklentisinin yükleneceğini seçer (bkz. [ADR-0002](adr/0002-sim-gercek-ros2-control.md)):

```
                        diff_drive_controller   (hep aynı)
                                  │ velocity command / position+velocity state
                                  ▼
          ┌───────────────────────┼─────────────────────────┐
  hardware:=mock          hardware:=isaac              hardware:=real
  mock_components/        topic_based_ros2_control/    amr_hardware/
  GenericSystem           TopicBasedSystem             AmrSystemHardware
  (komutu durum olarak    /isaac_joint_commands ──▶    seri port ──▶ MCU ──▶ motor
   geri yansıtır)         /isaac_joint_states   ◀──    enkoder  ◀── MCU
```

---

## 4. TF ağacı

REP-105'e uyar. **Her dönüşümün tek bir sahibi vardır.**

```
map
└── odom                          ◀ slam_toolbox | amcl
    └── base_footprint            ◀ ekf_filter_node  (F3 öncesi: diff_drive_controller)
        └── base_link             ◀ robot_state_publisher (URDF'ten)
            ├── left_wheel_link       ◀ /joint_states ile döner
            ├── right_wheel_link      ◀ /joint_states ile döner
            ├── front_caster_link
            ├── rear_caster_link
            ├── lidar_link
            ├── imu_link
            └── camera_link
                └── camera_optical_frame
```

| Çerçeve | Anlamı | Üstünden bu çerçeveye TF'i yayınlayan |
|---|---|---|
| `map` | Dünyaya sabit; global olarak doğru ama sıçrayabilir | (kök) |
| `odom` | Sürekli ve pürüzsüz; zamanla kayar | slam_toolbox / amcl (`map → odom`) |
| `base_footprint` | Robotun zemindeki izdüşümü (2B planlama bunu kullanır) | ekf_filter_node (`odom → base_footprint`) |
| `base_link` | Tekerlek aks yüksekliğinde gövde merkezi | robot_state_publisher |
| `*_optical_frame` | Kamera optik çerçevesi: z ileri, x sağ, y aşağı | robot_state_publisher |

---

## 5. Arayüz sözleşmeleri (topic ve action)

| Topic / Action | Tip | Yayınlayan | Dinleyen | Faz |
|---|---|---|---|---|
| `/clock` | `rosgraph_msgs/Clock` | Isaac Sim | herkes (`use_sim_time`) | F1 |
| `/scan` | `sensor_msgs/LaserScan` | Isaac / lidar sürücüsü | slam, costmap | F1 |
| `/imu/data` | `sensor_msgs/Imu` | Isaac / IMU sürücüsü | ekf | F1 |
| `/camera/color/image_raw` | `sensor_msgs/Image` | Isaac / kamera sürücüsü | vision | F1 |
| `/camera/color/camera_info` | `sensor_msgs/CameraInfo` | Isaac / kamera sürücüsü | vision | F1 |
| `/camera/depth/image_raw` | `sensor_msgs/Image` | Isaac / kamera sürücüsü | object_detector | F1 |
| `/camera/depth/points` | `sensor_msgs/PointCloud2` | Isaac / kamera sürücüsü | pointcloud | F1 |
| `/ground_truth/odom` | `nav_msgs/Odometry` | Isaac (sadece sim) | değerlendirme (evo) | F1 |
| `/isaac_joint_commands` | `sensor_msgs/JointState` | topic_based_ros2_control | Isaac | F2 |
| `/isaac_joint_states` | `sensor_msgs/JointState` | Isaac | topic_based_ros2_control | F2 |
| `/cmd_vel_teleop` | `geometry_msgs/TwistStamped` | teleop | twist_mux | F2 |
| `/cmd_vel_auto` | `geometry_msgs/TwistStamped` | Nav2 collision_monitor | twist_mux | F5 |
| `/e_stop` | `std_msgs/Bool` | operatör / donanım | twist_mux (kilit) | F2 |
| `/cmd_vel` | `geometry_msgs/TwistStamped` | twist_mux | diff_drive_controller | F2 |
| `/joint_states` | `sensor_msgs/JointState` | joint_state_broadcaster | robot_state_publisher | F2 |
| `/diff_drive_controller/odom` | `nav_msgs/Odometry` | diff_drive_controller | ekf | F2 |
| `/odometry/filtered` | `nav_msgs/Odometry` | ekf | Nav2, izleme | F3 |
| `/map` | `nav_msgs/OccupancyGrid` | slam_toolbox / map_server | Nav2 | F4 |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Nav2 | mission_manager | F5 |
| `/follow_waypoints` | `nav2_msgs/action/FollowWaypoints` | Nav2 | mission_manager | F5 |
| `/perception/markers` | `geometry_msgs/PoseArray` | aruco_detector | docking | F7 |
| `/perception/obstacles_cloud` | `sensor_msgs/PointCloud2` | obstacle_extractor | Nav2 costmap | F8 |
| `/perception/clusters` | `vision_msgs/Detection3DArray` | obstacle_extractor | izleme | F8 |
| `/perception/detections_2d` | `vision_msgs/Detection2DArray` | object_detector | izleme | F9 |
| `/perception/detections_3d` | `vision_msgs/Detection3DArray` | object_detector | tracker | F9 |
| `/perception/tracks` | `amr_interfaces/TrackedObjectArray` | tracker | mission_manager | F10 |
| `/battery_state` | `sensor_msgs/BatteryState` | battery_sim / BMS | mission_manager | F11 |
| `/dock_robot`, `/undock_robot` | `opennav_docking_msgs/action/*` | Nav2 docking_server | mission_manager | F11 |
| `/mission/status` | `amr_interfaces/MissionStatus` | mission_manager | izleme | F11 |

---

## 6. Hız komut zinciri ve güvenlik

```
 teleop ───────────── /cmd_vel_teleop (öncelik 100) ──┐
                                                      ├──▶ twist_mux ──/cmd_vel──▶ diff_drive_controller
 Nav2: controller_server ─▶ velocity_smoother         │        ▲
       ─▶ collision_monitor ── /cmd_vel_auto (10) ────┘        │
                                                      /e_stop (kilit, 255): true → çıkış sıfır
```

- **collision_monitor**, Nav2 komutlarını son anda engel bölgelerine göre yavaşlatır veya durdurur.
- **twist_mux**, operatörün her zaman Nav2'yi geçersiz kılmasını ve acil stop kilidini sağlar.
- **diff_drive_controller**'daki `cmd_vel_timeout` en son güvenlik ağıdır: komut gelmezse durur.
- Gerçek robotta buna **donanımsal acil stop** ve MCU tarafında watchdog eklenir (F13).

---

## 7. İki seviyeli Behavior Tree

```
 mission_manager (amr_behavior)          ← SENİN görev ağacın: "ne yapılacak?"
   ReactiveFallback
   ├── Batarya düşük? → DockRobot ─────────────┐
   ├── İnsan izleniyor? → ApproachTrackedObject │  action çağrıları
   └── Patrol → FollowWaypoints ───────────────┤
                                               ▼
 bt_navigator (Nav2)                     ← Nav2'nin navigasyon ağacı: "oraya nasıl gidilir?"
   RecoveryNode
   ├── PipelineSequence: ComputePathToPose → FollowPath
   └── Recovery: ClearCostmap → Spin → Wait → BackUp
```

Görev ağacı Nav2'nin ağacını **değiştirmez**, onu bir action sunucusu gibi kullanır (bkz. [ADR-0003](adr/0003-iki-seviyeli-bt.md)).

---

## 8. Döngü frekansları

| Döngü | Hedef frekans | Not |
|---|---|---|
| controller_manager (ros2_control) | 50 Hz | `controllers.yaml: update_rate` |
| IMU | ≥ 100 Hz | |
| EKF | 30 Hz | |
| Nav2 controller_server | 20 Hz | Yerel planlayıcı |
| Kamera / algılama | 15 – 30 Hz | GPU'ya bağlı |
| LiDAR | 10 Hz | |
| Görev BT tick | 10 Hz | |
| Nav2 planner_server | ~1 Hz | BT tarafından yeniden planlama |

---

## 9. Paketler ve bağımlılık yönü

```
amr_bringup ──▶ (hepsini başlatır)

amr_behavior ──▶ amr_interfaces, nav2_msgs, opennav_docking_msgs
amr_tracking ──▶ amr_interfaces, vision_msgs
amr_vision   ──▶ vision_msgs, cv_bridge
amr_pointcloud ─▶ PCL, vision_msgs
amr_planners ──▶ nav2_core, nav2_costmap_2d
amr_navigation ▶ nav2_bringup (config + launch)
amr_slam ─────▶ slam_toolbox (config + launch)
amr_localization ▶ robot_localization
amr_control ──▶ ros2_controllers, twist_mux (config)
amr_hardware ─▶ hardware_interface, pluginlib
amr_description ▶ xacro, robot_state_publisher
amr_sim ──────▶ (Isaac Sim USD sahneleri ve betikleri)
amr_interfaces ▶ (sadece mesaj tanımları; kimseye bağımlı değil)
```

**Kural:** Bağımlılık sadece aşağı ve yana doğru olabilir. `amr_interfaces` hiçbir pakete bağımlı olmaz; böylece döngüsel bağımlılık oluşamaz.
