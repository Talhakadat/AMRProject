# AMR · Otonom Mobil Robot

Diferansiyel sürüşlü bir otonom mobil robot. Önce **Isaac Sim**'de geliştirilir, sonra **ros2_control** sayesinde aynı yazılımla **gerçek donanıma** taşınır.

Kullanılan teknolojiler: ROS 2 Jazzy · Isaac Sim · ros2_control · Kalman filtresi (EKF) · SLAM (slam_toolbox) · Nav2 ve planlayıcılar · OpenCV · PCL · nesne tespiti ve takibi · Behavior Tree (BT.CPP v4)

> Bu repo aynı zamanda bir **öğrenme rotası**. Her faz, ayrı çalışılan bir konunun sisteme entegre edilmesiyle biter.
> 👉 **Başlangıç noktası:** [`docs/ROADMAP.md`](docs/ROADMAP.md)

---

## Final hedef

Depo ortamında robot: haritayı çıkarır → devriye noktalarını gezer → engellerden kaçar → insanları ve paletleri tespit edip takip eder → batarya azalınca ArUco işaretli şarj istasyonuna yanaşır. Hepsini önce Isaac Sim'de, sonra **sadece `hardware:=real` değiştirilerek** gerçek robotta yapar.

---

## Mimari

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

Ayrıntılar (veri akışı, TF ağacı, topic sözleşmeleri, hız komut zinciri): [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

---

## Klasör yapısı

```
AMRProject/
├── README.md                  ← buradasın
├── docs/
│   ├── ROADMAP.md             ← faz faz rota: öğren → entegre et → doğrula → belgele
│   ├── ARCHITECTURE.md        ← katmanlar, veri akışı, TF, topic sözleşmeleri
│   ├── CONVENTIONS.md         ← isimlendirme, git akışı, kod stili
│   ├── adr/                   ← mimari karar kayıtları (neden böyle yaptık?)
│   └── journal/               ← her fazın sonunda doldurulan günlük
├── playground/                ← AYRI ÇALIŞMA alanı (colcon derlemez)
└── src/                       ← ÜRETİM alanı: ROS 2 paketleri
    ├── amr_interfaces         ortak    mesaj tanımları
    ├── amr_description        ortak    URDF/xacro, ros2_control tanımı
    ├── amr_sim                L0       Isaac Sim sahneleri
    ├── amr_hardware           L0       gerçek robot donanım arayüzü
    ├── amr_control            L1       ros2_control kontrolcüleri, twist_mux
    ├── amr_localization       L2       EKF sensör füzyonu
    ├── amr_slam               L2       haritalama ve konumlama
    ├── amr_vision             L3       OpenCV, ArUco, nesne tespiti
    ├── amr_pointcloud         L3       PCL engel çıkarma
    ├── amr_tracking           L3       Kalman tabanlı çoklu nesne takibi
    ├── amr_navigation         L4       Nav2 yapılandırması
    ├── amr_planners           L4       kendi planlayıcı eklentilerin
    ├── amr_behavior           L5       görev Behavior Tree'si
    └── amr_bringup            tümü     sistemi başlatma
```

Her paket klasöründe şimdilik sadece bir README var: paketin amacı, sözleşmesi, hangi fazda oluşturulacağı ve içine neler geleceği. Paketi, fazı geldiğinde `ros2 pkg create` ile oluşturursun.

---

## Rota ve ilerleme

| | Milestone | Fazlar | Sonunda robot... |
|---|---|---|---|
| ⬜ | **M1 · Hareket** | F0 Ortam · F1 Model ve Isaac Sim · F2 ros2_control | Isaac Sim'de klavyeyle sürülüyor |
| ⬜ | **M2 · Konum** | F3 Sensör füzyonu ve Kalman · F4 SLAM | Nerede olduğunu biliyor, harita çıkarıyor |
| ⬜ | **M3 · Otonomi** | F5 Nav2 ve BT'ye giriş · F6 Planlayıcılar | Haritada hedefe kendi gidiyor |
| ⬜ | **M4 · Algı** | F7 OpenCV · F8 PCL · F9 Tespit · F10 Takip | Nesneleri görüyor, tanıyor, takip ediyor |
| ⬜ | **M5 · Karar** | F11 Görev BT'si · F12 Entegrasyon ve test | Görevini kendisi yönetiyor |
| ⬜ | **M6 · Gerçek dünya** | F13 Sim2Real | Aynı yazılımla gerçek robotta çalışıyor |

Bir milestone bitince ⬜ → ✅ yap ve etiketle (`git tag v0.1.0-M1`).

### Her fazın döngüsü

```
 1. ÖĞREN            2. ENTEGRE ET             3. DOĞRULA              4. BELGELE
 playground/  ──▶   src/<paket>/      ──▶    Isaac Sim'de       ──▶   docs/journal/
 (ROS'suz, saf       (sözleşmeye uyan          bitti kriterleri         + gerekirse ADR
  konu çalışması)     ROS düğümü)               ölçülerek)
```

---

## Gereksinimler

| | |
|---|---|
| İşletim sistemi | Ubuntu 24.04 |
| ROS 2 | Jazzy ([ADR-0001](docs/adr/0001-ros2-jazzy-ve-isaac-sim.md)) |
| Simülatör | NVIDIA Isaac Sim (ROS 2 Jazzy destekli güncel sürüm) |
| Donanım | NVIDIA RTX GPU (Isaac Sim için zorunlu) |

## Dokümanlar

- [Yol haritası](docs/ROADMAP.md): fazlar, alıştırmalar, sözleşmeler, bitti kriterleri
- [Mimari](docs/ARCHITECTURE.md): katmanlar, veri akışı, TF ağacı, topic tablosu
- [Kurallar](docs/CONVENTIONS.md): isimlendirme, git, kod stili, test
- [Mimari kararlar (ADR)](docs/adr/): Jazzy seçimi · sim/gerçek ayrımı · iki seviyeli BT
- [Faz günlüğü şablonu](docs/journal/SABLON.md)
