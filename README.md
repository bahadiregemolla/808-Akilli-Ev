# ESP32 Tabanlı Akıllı Ev Sistemi

ESP32 ile röle, dimmer, sensör ve OLED ekran kontrolü için hazırlanmış okul projesi. Proteus 8.13 şeması ve tek yüzlü PCB çizimi.

> ## ⚠️ 230 V ŞEBEKEYE BAĞLAMAYIN
> Bu kart şebeke gerilimi için güvenli değildir:
> - **R8 (3,3 kΩ, ½ W)** 230 V'ta yaklaşık 16 W harcar ve yanar.
> - Röle/triyak hatları ile düşük gerilim arasındaki en küçük mesafe yaklaşık **0,6 mm**'dir. Bu, şebeke yalıtımı için yeterli değildir.
>
> *Do not connect this board to 230 V mains. R8 would overheat and the isolation distance is too small.*

## İçerik

| Dosya | Açıklama |
|---|---|
| `808_akilli_ev.pdsprj` | Proteus projesi (şema ve PCB) |
| `PROTEUS.md` | Proteus projelerini inceleme ve düzeltme notları (İngilizce) |

## Devre

- ESP32 geliştirme kartı ve I2C OLED ekran
- ULN2003 ile sürülen 4 röle, her röle için durum LED'i
- Triyaklı dimmer ve sıfır geçiş algılama
- PIR, DS18B20, LDR ve MQ-2 sensör girişleri
- 3 MOSFET çıkışı, buzzer ve fan çıkışları
- 7805 ile 12 V'tan 5 V besleme

## PCB

- 95,25 × 95,25 mm, tek yüzlü bakır
- 45 atlama teli (jumper), hepsi yatay veya dikey
- Düşük gerilim tarafında GND düzlemi
- Proteus'ta CRC ve DRC hatası yok

## Üretmeden önce

- Kart yalnızca Proteus'ta kontrol edildi. Üretilmiş ve denenmiş bir kart değildir.
- 29 atlama teli ESP32 ve OLED modüllerinin altından geçer. Bu modülleri dişi header üzerine takın.
- Bazı yollar pedlere çok yakındır. Evde baskı yapacaksanız kısa devre kontrolü yapın.
- 3D model dosyaları depoda yoktur, bu yüzden 3D görünümde bazı parçalar eksik olabilir.

## Hazırlayan

Bahadır Ege MOLLA (808)
