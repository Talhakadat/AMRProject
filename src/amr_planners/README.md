# amr_planners · Kendi planlayıcı eklentilerin

> Nav2'ye takılan kendi global planlayıcın ve yerel kontrolcün.

| Katman | Faz | Paket tipi | Durum |
|---|---|---|---|
| L4 · Navigasyon | F6 | `ament_cmake` (C++, pluginlib) | ⬜ Henüz oluşturulmadı |

## Sözleşme

| Yön | Arayüz | Not |
|---|---|---|
| Uygular | `nav2_core::GlobalPlanner` | `amr_planners::AStarPlanner` |
| Uygular | `nav2_core::Controller` | `amr_planners::PurePursuitController` (bonus) |
| Seçim | `nav2_params.yaml` içindeki `plugin:` satırı |  |

## Bu pakette olacaklar

| Dosya | Faz | İçerik |
|---|---|---|
| `src/astar_planner.cpp` | F6 |  |
| `src/pure_pursuit_controller.cpp` | F6 bonus |  |
| `planner_plugins.xml` | F6 | pluginlib tanımı |
| `test/` | F6 | A* birim testleri |
| `benchmark/` | F6 | planlayıcı karşılaştırma sonuçları (CSV + grafik) |

## Notlar

- Benchmark sonucuna göre seçtiğin kombinasyonu ADR olarak yaz.

---

Ayrıntılı adımlar ve bitti kriterleri: [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
