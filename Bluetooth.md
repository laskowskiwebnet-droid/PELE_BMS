# 1. PELE BMS · Bluetooth

[Otwórz film MP4](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/1-Bluetooth.mp4) · Ilustracje poglądowe

## 1. Jak korzystać z PELE BMS

Zacznij od telefonu obok baterii. Kiedy zobaczysz pomiary, możesz dodać podgląd zdalny lub Home Assistant.

- 01   /   Bluetooth — **`Odczyt przy bateriach`**
- 02   /   Tailscale — **`Drugi telefon lub komputer`**
- 03   /   MQTT — **`Home Assistant`**

Do lokalnych odczytów nie potrzebujesz konta PELE BMS, Tailscale ani Home Assistanta.

<img width="360" src="PLBMS-1-01.png" alt="Jak korzystać z PELE BMS">

## 2. Pobierz i otwórz instalator APK

[Umowa licencyjna / License agreement](LICENCJA-0.8.10.md) · [Najnowsze wydanie / Latest release](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/latest)

Po instalacji wybierz język i przeczytaj umowę do końca. Aby kontynuować, zaznacz akceptację i wybierz OK. Ilustracje przedstawiają starszą wersję.

Na telefonie z Androidem 8 lub nowszym wejdź na GitHub. Otwórz repozytorium laskowskiwebnet-droid/PELE_BMS.

- Releases   /   Assets — **`PELE-BMS-0.8.10.apk`**
- Pierwsza instalacja — **`Zainstaluj`**
- Poprzednia wersja — **`Aktualizuj`**

Jeśli musisz zezwolić na instalację z tego źródła, po instalacji cofnij zgodę. Zachowaj Play Protect i dane poprzedniej wersji.

<img width="360" src="PLBMS-1-02.png" alt="Pobierz i otwórz instalator APK">

## 3. Wybierz tryb Gateway

Uruchom PELE BMS na telefonie, który zostaje przy magazynie. Włącz Bluetooth i rozłącz aplikację producenta z BMS.

- Wybierz tryb PELE BMS — **`Gateway · Bluetooth i MQTT`**
- Uprawnienia — **`Urządzenia w pobliżu`**
- Praca w tle — **`Zezwól na powiadomienia`**

Na Androidzie 8–11 skanowanie może wymagać lokalizacji. Pole MQTT możesz zostawić puste.

<img width="360" src="PLBMS-1-03.png" alt="Wybierz tryb Gateway">

## 4. Dodaj pierwszy pakiet

Podejdź z telefonem do pakietu. Otwórz Ustawienia w PELE BMS. Poczekaj na zakończenie wyszukiwania.

- Ustawienia — **`+ Wyszukaj urządzenia BLE`**
- Lista wyników — **`Dotknij swojego BMS`**
- Profil BMS · 16S — **`Sprawdź model`**

Jeśli nic nie widać, sprawdź uprawnienia i upewnij się, że urządzenie nie jest połączone z innym telefonem.

<img width="360" src="PLBMS-1-04.png" alt="Dodaj pierwszy pakiet">

## 5. Zapisz i dodaj kolejne BMS-y

Sprawdź, czy wykryty profil pasuje do Twojego BMS. Powtórz wyszukiwanie i zapisywanie osobno dla każdego urządzenia.

- Pakiet na osobnej magistrali — **`Zaznacz „Poza magistralą”`**
- Po sprawdzeniu ustawień — **`Zapisz`**
- Następny pakiet — **`Wyszukaj ponownie`**

Do wspólnej sumy włączaj wyłącznie pakiety połączone równolegle na jednej magistrali.

<img width="360" src="PLBMS-1-05.png" alt="Zapisz i dodaj kolejne BMS-y">

## 6. Sprawdź pierwsze pomiary

Wróć na ekran główny. Po uruchomieniu odczytu dotknij karty pakietu, aby obejrzeć szczegóły.

- Ekran główny — **`Uruchom odczyt`**
- Karta pakietu — **`SOC, napięcie i prąd`**
- Szczegóły — **`Ogniwa i temperatury`**

Porównaj wartości i znak prądu z aplikacją producenta. Łącz aplikacje po kolei. Po restarcie telefonu wznów odczyt ręcznie.

<img width="360" src="PLBMS-1-06.png" alt="Sprawdź pierwsze pomiary">

