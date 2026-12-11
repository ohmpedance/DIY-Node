# DIY Node

**[Türkçe](#türkçe) · [English](#english)**

<p align="center">
  <img src="gorseller/pcb_ust.png" width="620" alt="DIY Node">
</p>

---

## Türkçe

Evde havyayla lehimlenebilen, kendin yap bir Meshtastic node'u. Ohmpedance'ın ilk açık kaynak donanım projesi.

Kartın üzerinde bir EBYTE E22-900M22S LoRa modülü ve bir nRF52840 Pro Micro var. Fabrikada dizilmiş tek bir parça yok, her şeyi kendin lehimliyorsun. Meshtastic'in hazır "NRF52 Pro-micro DIY" firmware'iyle kod değişikliği olmadan çalışıyor.

| | |
|---|---|
| Radyo | E22-900M22S (SX1262, 22 dBm, 868 MHz) |
| İşlemci | nRF52840, Bluetooth ile telefona bağlanır |
| Besleme | USB Type-C, 5 V (pil yok) |
| Kart | 60 × 43 mm, 2 katman, 1,6 mm, 3 adet M3 delik |
| Firmware | Meshtastic, NRF52 Pro-micro DIY |

### Dosyalar

- **DIY_Node_v1.0_gerber.zip**: Kartı sipariş etmek için. Zip'i açmadan PCB üreticisine yükle. 2 katman, 1,6 mm; dizgi (assembly) seçme.
- **DIY Node - Şematik.pdf**: Devre şeması.
- **DIY_Node_BOM.xlsx**: Malzeme listesi (BOM).
- **TR/DIY Node - Malzeme Seçimi.pdf**: Hangi parçanın hangi modeli alınmalı ve nereden bulunur. Sipariş vermeden önce oku.
- **TR/DIY Node - Montaj ve Kurulum.pdf**: Lehim sırası ve firmware yükleme.
- **gorseller/**: Kart görselleri.

### Kısaca yapım

1. Parçaları al. LoRa modülü tam olarak E22-900M22S olmalı.
2. Sırayla lehimle: önce E22, sonra Pro Micro.
3. Anteni tak. Anten takılı değilken yayın yapma.
4. Pro Micro'da eski bootloader (0.6.0) varsa önce güncelle, sonra Meshtastic'i yükle ve bölgeyi `EU_868` seç.

Ayrıntılar `TR` klasöründeki PDF'lerde.

---

## English

A hand-solderable, do-it-yourself Meshtastic node. The first open-source hardware project from Ohmpedance.

The board carries an EBYTE E22-900M22S LoRa module and an nRF52840 Pro Micro. Nothing is factory-assembled; you solder everything yourself. It runs Meshtastic's stock "NRF52 Pro-micro DIY" firmware with no code changes.

| | |
|---|---|
| Radio | E22-900M22S (SX1262, 22 dBm, 868 MHz) |
| MCU | nRF52840, connects to your phone over Bluetooth |
| Power | USB Type-C, 5 V (no battery) |
| Board | 60 × 43 mm, 2 layers, 1.6 mm, 3 × M3 holes |
| Firmware | Meshtastic, NRF52 Pro-micro DIY |

### Files

- **DIY_Node_v1.0_gerber.zip**: For ordering the board. Upload the zip as-is to any PCB maker. 2 layers, 1.6 mm; do not select assembly.
- **DIY Node - Şematik.pdf**: Schematic.
- **DIY_Node_BOM.xlsx**: Bill of materials (BOM).
- **EN/DIY Node - Part Selection.pdf**: Which model to buy for each part. Read it before ordering.
- **EN/DIY Node - Assembly and Setup.pdf**: Soldering order and firmware flashing.
- **gorseller/**: Board images.

### Quick build

1. Buy the parts. The LoRa module must be exactly E22-900M22S.
2. Solder in order: E22 first, then the Pro Micro.
3. Attach the antenna. Never transmit without an antenna.
4. If the Pro Micro has the old bootloader (0.6.0), update it first, then flash Meshtastic and set the region to `EU_868` (or your local region).

Details are in the PDFs in the `EN` folder.
