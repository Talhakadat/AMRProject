# ADR-0003: İki seviyeli Behavior Tree (görev BT'si + Nav2 BT'si)

- **Durum:** Kabul edildi
- **Tarih:** 2026-12-13
- **Faz:** F11

## Bağlam
Nav2'nin `bt_navigator`'ı zaten bir Behavior Tree çalıştırır (planla → takip et → başarısızsa kurtarma davranışları). Görev mantığını (devriye, şarj, insana yaklaşma) nereye koyacağımıza karar vermemiz gerekiyor.

## Seçenekler
1. **Görev mantığını Nav2'nin BT XML'ine gömmek:** Tek ağaç. Ancak navigasyon ve görev birbirine karışır; Nav2 güncellemeleri ağacı bozar; görev mantığı Nav2 olmadan test edilemez.
2. **Ayrı görev BT'si (`amr_behavior`), Nav2'yi action arayüzüyle çağırır:** İki ağaç, net sorumluluk ayrımı.
3. **Durum makinesi (SMACH/FlexBE):** Olgun, ancak kesme (preemption) ve öncelik mantığı BT'ye göre daha zahmetli; proje hedeflerinden biri BT öğrenmek.

## Karar
**Seçenek 2.** `mission_manager` (BT.CPP v4) "ne yapılacak?" sorusunu, Nav2'nin `bt_navigator`'ı "oraya nasıl gidilir?" sorusunu yanıtlar.

## Gerekçe
- Nav2'nin kurtarma davranışları (spin, backup, clear costmap) olduğu gibi korunur.
- Görev ağacı, sahte (mock) action sunucularıyla Isaac Sim olmadan birim test edilebilir.
- Katman kuralına uyar: L5 sadece L4'ün arayüzünü (action) bilir, içini bilmez.

## Sonuçlar
- İki ağacın durumu ayrı ayrı izlenir (Groot2'de iki bağlantı).
- Görev ağacı, Nav2 action'larını iptal edebilmeli (`halt()` → cancel goal). Bu, F11'in en önemli test maddesidir.
- Nav2'nin ağacı özelleştirilecekse (ör. özel bir kurtarma davranışı) bu ayrı bir XML olarak `amr_navigation/behavior_trees/` altına konur.
