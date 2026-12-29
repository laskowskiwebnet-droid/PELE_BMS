# PELE BMS 0.8.10 · Android

> **Umowa licencyjna 1.0 / License agreement 1.0**  
> **PL** · Tylko odczyt danych. PELE BMS nie zmienia ustawień BMS. Bezpłatnie do użytku osobistego. Przy pierwszym uruchomieniu, także po aktualizacji ze starszej wersji, wymagana jest akceptacja umowy.  
> **EN** · Read-only monitoring. PELE BMS cannot change BMS settings. Free for personal use. You must accept the agreement on first launch, including after upgrading from an earlier release.

**[Pełna treść umowy po polsku i angielsku / Full agreement in Polish and English](LICENCJA-0.8.10.md)**

[**Pobierz / Download Android APK · 0.8.10**](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.10/PELE-BMS-0.8.10.apk) · [Releases](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/latest)

SHA-256 · `b4d45601dc766169b6cbf14bbece1f5009ab833f4bc3145b564571b818701726`

## Polski

### Instalacja i pierwsze uruchomienie

1. Android 8 lub nowszy. Przed aktualizacją wyeksportuj kopię ustawień i zachowaj hasło osobno. Kopia pomija połączenia, hasła i liczniki energii.
2. Zatrzymaj odczyt, otwórz APK i wybierz **Aktualizuj**. Przy pierwszej instalacji wybierz **Zainstaluj**. Jeśli Android żąda usunięcia dotychczasowej aplikacji, przerwij. LAB to osobna instalacja.
3. Na telefonie Gateway wybierz język, potwierdź i przewiń umowę do końca. Jeśli akceptujesz warunki, zaznacz pole i wybierz **OK**. Odmowa zamyka aplikację. Akceptacja jest zapisana lokalnie, a umowę znajdziesz w ustawieniach.
4. Sprawdź listę baterii i wznów odczyt. Sprawdź aktualność danych w Remote, MQTT i Home Assistant, jeśli z nich korzystasz.

### Co zmieniło się od 0.8.6

- **Język** · Wybór języka i umowa w 11 językach. Poza polskim i angielskim część interfejsu Androida pozostaje po angielsku lub polsku. Panel WWW obsługuje PL i EN.
- **Wygląd** · 8 motywów, kompaktowe ustawienia, pasek stanu BLE, MQTT i HA oraz wyróżnienie wybranej karty. Dotknij głównego zegara lub zegara baterii, aby wybrać jeden z 13 wzorów SOC. W ustawieniach Androida wybór dla wszystkich BMS resetuje wyjątki.
- **Kolor SOC** · Według motywu, własny #RRGGBB albo automatyczny. Poniżej 20% czerwony, od 20% do poniżej 50% żółty, od 50% zielony. To kolory wyświetlacza, bez wpływu na zabezpieczenia.
- **WWW** · Po zalogowaniu kliknij zegar na karcie lub w podsumowaniu. Przeglądarka pamięta własny motyw i wzory według numerów kart. Po zmianie kolejności sprawdź przypisania. Logowanie bez zmian.
- **Dostęp** · Osobna sekcja pracy w tle, adres HTTPS i QR dla LAN lub Tailscale. QR zawiera tylko adres. Sprawdź certyfikat przed logowaniem. Poza domem połącz oba urządzenia z tą samą siecią Tailscale. Opcjonalne ponawianie jest domyślnie wyłączone. Po włączeniu Gateway z HTTPS może ponowić próbę również po ręcznym rozłączeniu VPN, nie częściej niż co 5 minut.
- **BMS** · 11 profili komunikacji. Daren BMS (Docan) korzysta z JBD. Marsun GenixGreen ES-BOX12F MAX+ i ES-BOX12 MAX+ G-B04 używają próbnie JK02. Felicity LV JSON 16S jest eksperymentalny. Porównaj odczyty z aplikacją producenta przed uwzględnieniem pakietu w sumie. Deye, SOLBAT i Power LAB wymagają weryfikacji BLE. Katalog nie potwierdza zgodności. Brak dekodera HV. Nie używaj profili 16S do HV.
- **Diagnostyka** · Rozszerzone GATT, podgląd RAM, ograniczenie odrysowywania i stały bufor BLE. Eksport ustawień obejmuje motyw i zegary. Starsze klienty Remote mogą nie rozpoznać Felicity.
- **Aktualizacje** · Sprawdzanie GitHuba domyślnie co około 3 dni. Możesz je wyłączyć w ustawieniach. Strzałka sygnalizuje nowszą wersję. Instalacja pozostaje ręczna.
- **Autor** · E-mail i nazwa WhatsApp do skopiowania, dobrowolne wsparcie przez PayPal lub BuyCoffee. Usunięto numer telefonu, BLIK i formularz zgłaszania BMS. Aplikacja nie wymaga płatności ani konta autora.

## English

### Installation and first launch

1. Use Android 8 or later. Export settings before updating and keep the password separately. The backup excludes connections, passwords and energy counters.
2. Stop monitoring, open the APK and choose **Update**, or **Install** for a fresh installation. Stop if Android asks you to uninstall the existing app. LAB is a separate installation.
3. On the Gateway phone, select and confirm your language, then scroll through the agreement. If you agree, tick the box and select **OK**. Declining closes the app. Acceptance is stored locally. You can review the terms in Settings.
4. Check your batteries, resume monitoring and verify fresh readings in Remote, MQTT and Home Assistant if used.

### Changes since 0.8.6

- **Language** · Language selection and agreement in 11 languages. Some Android screens remain in English or Polish. The web dashboard supports English and Polish.
- **Appearance** · Eight themes, compact settings, BLE/MQTT/HA status and selected card highlights. Tap the main gauge or a battery gauge to choose one of 13 SOC styles. Choosing all packs on Android resets individual overrides.
- **SOC color** · Use the theme, choose #RRGGBB or select automatic colors. Red below 20%, yellow from 20% to below 50%, green from 50%. Display only. These thresholds do not control protection settings.
- **Web** · After signing in, click the summary gauge or a battery gauge. Each browser stores its own theme and styles by card number. Check assignments after reordering. The login screen is unchanged.
- **Access** · Separate background settings, HTTPS addresses and QR for LAN or Tailscale. QR contains only the address. Verify the certificate before signing in. For remote access join both devices to the same Tailscale network. Optional retries are off by default. When enabled, an HTTPS Gateway can request reconnection even after manual VPN disconnection, at most once every five minutes.
- **BMS** · Eleven communication profiles. Daren BMS (Docan) uses JBD. Marsun GenixGreen ES-BOX12F MAX+ and ES-BOX12 MAX+ G-B04 use experimental JK02 mapping. Felicity LV JSON 16S is experimental. Compare readings with the vendor app before including a pack in totals. Deye, SOLBAT and Power LAB still require BLE verification. Catalog listings do not guarantee compatibility. No HV decoder. Do not use 16S profiles for HV systems.
- **Diagnostics** · Expanded GATT details, RAM diagnostics, fewer redraws and fixed BLE buffers. Settings backup covers themes and gauges. Older Remote clients may not recognize Felicity.
- **Updates** · GitHub checks run roughly every three days by default. Disable them in Settings if preferred. An arrow flags a newer release. Installation is manual.
- **Author** · Email and a copyable WhatsApp handle, optional PayPal or BuyCoffee support. Phone number, BLIK and the BMS reporting form were removed. No payment or registration with the author required.

## Instrukcje obrazkowe i filmy / Illustrated guides and videos

Materiały z 0.8.5 pokazują wcześniejszy wygląd. Użyj instalatora z początku strony.  
These Polish guides show the 0.8.5 interface. Use the installer at the top of this page.

Telefon przy bateriach może sam wyświetlać pomiary. Podgląd przez Tailscale i integracja z Home Assistantem to niezależne opcje. Po pierwszej części wybierz tę, której potrzebujesz.

<img width="220" src="PLBMS-1-01.png" alt="Trzy tryby"> <img width="220" src="PLBMS-2-04.png" alt="Adres bramki"> <img width="220" src="PLBMS-3-09.png" alt="Adres brokera">

[Cały film instruktażowy • 5 min 36 s](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/PELE-BMS-Instrukcja.mp4)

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
