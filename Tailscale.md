# 2. PELE BMS · Tailscale

[Otwórz film MP4](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/2-Tailscale.mp4) · Ilustracje poglądowe

## 1. Tailscale przy magazynie

Na głównym Androidzie, który łączy się przez Bluetooth z BMS-ami, zainstaluj Tailscale z Google Play.

- Tailscale — **`Zaloguj się`**
- Połączenie VPN — **`Zezwól i połącz`**
- Adres telefonu przy BMS-ach — **`Zapisz jego IP z Tailscale`**

Ten telefon zostaje przy bateriach z dostępem do internetu. Do samego MQTT w sieci lokalnej Tailscale jest opcjonalny.

<img width="360" src="PLBMS-2-01.png" alt="Tailscale przy magazynie">

## 2. Włącz HTTPS w PELE BMS

Zatrzymaj odczyt na głównym Androidzie. W Ustawieniach otwórz Gateway i włącz udostępnianie przez HTTPS.

- Dane do podglądu — **`Osobny login PELE BMS`**
- Unikalne hasło — **`Minimum 12 znaków`**
- Zapisz ustawienia — **`Uruchom odczyt`**

Zachowaj odcisk SHA-256 serwera z Gateway. Do podglądu używaj konta PELE BMS. Hasła do MQTT i Tailscale pozostają osobne.

<img width="360" src="PLBMS-2-02.png" alt="Włącz HTTPS w PELE BMS">

## 3. Zaloguj się na obu urządzeniach

Na drugim telefonie zainstaluj Tailscale z Google Play lub App Store. Na komputerze pobierz aplikację z tailscale.com/download.

- Tailscale — **`Zaloguj się i połącz`**
- Oba urządzenia — **`Ta sama sieć Tailscale`**
- Na liście urządzeń wybierz — **`Telefon przy BMS-ach`**

Na własnych urządzeniach możesz użyć tego samego konta Tailscale. Oba urządzenia muszą być połączone.

<img width="360" src="PLBMS-2-03.png" alt="Zaloguj się na obu urządzeniach">

## 4. Który adres wpisać?

Skopiuj adres IPv4 z Tailscale przypisany do telefonu przy bateriach. Zastąp nim przykład poniżej.

- Telefon przy BMS-ach · przykład — **`100.101.102.103`**
- Aplikacja Remote · sam adres — **`100.101.102.103`**
- Przeglądarka · pełny adres — **`https://100.101.102.103:8843/`**

Do tego połączenia nie potrzebujesz adresu Home Assistanta. Nie przekierowuj portu na routerze.

<img width="360" src="PLBMS-2-04.png" alt="Który adres wpisać?">

## 5. Otwórz tryb Remote

Na drugim Androidzie uruchom PELE BMS. Wybierz Remote i otwórz Połączenie z Gateway.

- Adres IPv4 bramki — **`Wpisz IP z Tailscale`**
- Odcisk SHA-256 dla Remote — **`Skopiuj z Gateway`**
- Login i hasło — **`Konto PELE BMS`**

Odcisk serwera znajdziesz w ustawieniach HTTPS pierwszego telefonu. Po zmianie certyfikatu zweryfikuj nowy odcisk.

<img width="360" src="PLBMS-2-05.png" alt="Otwórz tryb Remote">

## 6. Przygotuj HTTPS na bramce

Jeśli masz już zaufany certyfikat dla adresu Tailscale, pomiń ten krok. Przy pierwszej konfiguracji zostaw Tailscale włączony i zatrzymaj odczyt.

- Ustawienia na telefonie przy BMS — **`Chrome • certyfikat lokalny`**
- Sprawdź IP na liście adresów — **`Wystaw i włącz`**
- Zachowaj plik do weryfikacji — **`Eksportuj CA • .cer`**

Wznów odczyt. Nowy certyfikat zmienia odcisk Remote. Nie zastępuj działającego certyfikatu bez potrzeby.

<img width="360" src="PLBMS-2-06.png" alt="Przygotuj HTTPS na bramce">

## 7. Zweryfikuj certyfikat

Przenieś własny plik CA na urządzenie do podglądu. Porównaj cały odcisk SHA-256 CA z tym w sekcji certyfikatu lokalnego na bramce.

- Tylko przy pełnej zgodności — **`Zaufaj własnemu CA w systemie`**
- Adres z poprzedniego przykładu — **`https://100.101.102.103:8843/`**
- Po sprawdzeniu HTTPS — **`Zaloguj się kontem PELE BMS`**

Zaufanie obejmuje cały system. Jeśli przeglądarka nadal ostrzega, zatrzymaj się i sprawdź IP, certyfikat oraz datę.

<img width="360" src="PLBMS-2-07.png" alt="Zweryfikuj certyfikat">

## 8. Sprawdź działanie poza domem

Zostaw główny telefon przy bateriach. Na drugim telefonie wyłącz Wi-Fi i włącz transmisję danych. Na komputerze możesz użyć hotspotu.

- Telefon przy bateriach — **`Bluetooth i odczyt aktywne`**
- Oba urządzenia — **`Tailscale połączony`**
- Remote lub przeglądarka — **`Sprawdź świeżość danych`**

Jeśli nie ma połączenia, sprawdź adres bramki, działanie HTTPS i dostęp do portu TCP 8843 w swojej sieci Tailscale.

<img width="360" src="PLBMS-2-08.png" alt="Sprawdź działanie poza domem">

[Pobierz Tailscale](https://tailscale.com/download)