# PELE BMS 0.8.5 · Android

Telefon przy bateriach może sam wyświetlać pomiary. Podgląd przez Tailscale i integracja z Home Assistantem to niezależne opcje. Po pierwszej części wybierz tę, której potrzebujesz.

<img width="220" src="PLBMS-1-01.png" alt="Trzy tryby"> <img width="220" src="PLBMS-2-04.png" alt="Adres bramki"> <img width="220" src="PLBMS-3-09.png" alt="Adres brokera">

**[Pobierz instalator APK](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/PELE-BMS-0.8.5.apk)** · [Cały film instruktażowy • 5 min 36 s](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/PELE-BMS-Instrukcja.mp4)

| Początek | Instrukcja z ilustracjami | Co wpisujesz | Osobny film |
|---|---|---|---|
| 00:00 | [1. Lokalny odczyt przez Bluetooth](Bluetooth.md) | Wybierasz BMS i profil. Bez logowania i adresu IP. | [1:12](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/1-Bluetooth.mp4) |
| 01:12 | [2. Podgląd na drugim telefonie lub komputerze](Tailscale.md) | Adres Tailscale telefonu przy bateriach i konto podglądu PELE BMS. | [1:36](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/2-Tailscale.mp4) |
| 02:48 | [3. Home Assistant przez MQTT](MQTT.md) | Adres i port brokera oraz login i hasło do MQTT. | [2:48](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/3-MQTT.mp4) |

Przykładowe adresy zastąp własnymi. Jeśli Mosquitto działa w Home Assistant OS, w PELE BMS wpisz adres hosta Home Assistanta z portem brokera. Port panelu www Home Assistanta służy do innego połączenia.

Monitoruj pakiety LiFePO₄ 16S na jednym telefonie. Sprawdzaj stan naładowania (SOC), napięcie, prąd, ogniwa i temperatury. Aplikacja służy do odczytu. Nie zmienia ustawień BMS ani nie zastępuje jego zabezpieczeń.
## Gdy odczyt się zatrzyma

Po 15 sekundach bez danych aplikacja pomija pakiet w bieżącym zestawieniu. Sprawdź zasięg Bluetooth i uprawnienia. Jeśli odczyt zanika po wygaszeniu ekranu, sprawdź ograniczenia baterii i powiadomienia aplikacji. Po restarcie telefonu ponownie uruchom odczyt ręcznie.

[Polskie napisy do pełnego filmu](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/PELE-BMS-Instrukcja.srt) · Pobierz obok MP4. Filmy są bez dźwięku.
