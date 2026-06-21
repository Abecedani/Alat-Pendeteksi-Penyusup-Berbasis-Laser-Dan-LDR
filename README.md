  # Alat-Pendeteksi-Penyusup-Berbasis-Laser-Dan-LDR
KOMPONEN : </br>
    ESP32 NodeMCU (Board Mikrokontroler Utama) 
    DFPlayer Mini (Modul MP3 Player)
    Sensor LDR (Light Dependent Resistor / Sensor Cahaya)
    Push Button 4 Kaki (Sakelar Reset)
    Speaker Mini (Output Suara Alarm)
    MicroSD Card (Penyimpanan File Audio .mp3)
    Resistor 1 kΩ (2 buah)
    Resistor 10 kΩ (2 buah)
    Breadboard (Papan Rangkaian)
    Kabel Jumper (Secukupnya)
    Laser Pointer (Sumber Cahaya)


SKEMA PENGKABELAN :
    3V3 (ESP32) → Rel Positif ( + )
    GND (ESP32) → Rel Minus ( − )
    VCC (DFPlayer Pin 1) → Rel Positif ( + )
    GND (DFPlayer Pin 7) → Rel Minus ( − )
    TX2 / D17 (ESP32) → Resistor 1 kΩ → RX (DFPlayer Pin 2)
    RX2 / D16 (ESP32) → TX (DFPlayer Pin 3)
    SPK_1 (DFPlayer Pin 6) → Kabel Speaker 1
    SPK_2 (DFPlayer Pin 8) → Kabel Speaker 2
    Rel Positif ( + ) → Kaki LDR 1
    Kaki LDR 2 → D34 (ESP32) → Resistor 10 kΩ → Rel Minus ( − )
    Rel Positif ( + ) → Kaki Kiri Tombol
    Kaki Kanan Bawah Tombol → D25 (ESP32) → Resistor 10 kΩ → Rel Minus ( − )
