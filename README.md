  # Alat-Pendeteksi-Penyusup-Berbasis-Laser-Dan-LDR
KOMPONEN : </br>
    ESP32 NodeMCU (Board Mikrokontroler Utama) </br>
    DFPlayer Mini (Modul MP3 Player)</br>
    Sensor LDR (Light Dependent Resistor / Sensor Cahaya)</br>
    Push Button 4 Kaki (Sakelar Reset)</br>
    Speaker Mini (Output Suara Alarm)</br>
    MicroSD Card (Penyimpanan File Audio .mp3)</br>
    Resistor 1 kΩ (2 buah)</br>
    Resistor 10 kΩ (2 buah)</br>
    Breadboard (Papan Rangkaian)</br>
    Kabel Jumper (Secukupnya)</br>
    Laser Pointer (Sumber Cahaya)</br>


SKEMA PENGKABELAN :</br>
    3V3 (ESP32) → Rel Positif ( + )</br>
    GND (ESP32) → Rel Minus ( − )</br>
    VCC (DFPlayer Pin 1) → Rel Positif ( + )</br>
    GND (DFPlayer Pin 7) → Rel Minus ( − )</br>
    TX2 / D17 (ESP32) → Resistor 1 kΩ → RX (DFPlayer Pin 2)</br>
    RX2 / D16 (ESP32) → TX (DFPlayer Pin 3)</br>
    SPK_1 (DFPlayer Pin 6) → Kabel Speaker 1</br>
    SPK_2 (DFPlayer Pin 8) → Kabel Speaker 2</br>
    Rel Positif ( + ) → Kaki LDR 1</br>
    Kaki LDR 2 → D34 (ESP32) → Resistor 10 kΩ → Rel Minus ( − )</br>
    Rel Positif ( + ) → Kaki Kiri Tombol</br>
    Kaki Kanan Bawah Tombol → D25 (ESP32) → Resistor 10 kΩ → Rel Minus ( − )</br>
