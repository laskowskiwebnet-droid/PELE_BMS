# 3. PELE BMS · MQTT

[Otwórz film MP4](https://github.com/laskowskiwebnet-droid/PELE_BMS/releases/download/v0.8.5/3-MQTT.mp4) · Ilustracje poglądowe

## 1. Odczyty BMS w Home Assistant

Zacznij od działających odczytów Bluetooth w PELE BMS. Połącz telefon z domowym Wi-Fi.

- Telefon z Androidem — **`PELE BMS · Gateway`**
- Broker MQTT — **`Mosquitto`**
- Odbiorca pomiarów — **`Home Assistant`**

W tym przykładzie Mosquitto działa na tym samym urządzeniu co Home Assistant OS.

<img width="360" src="PLBMS-3-01.png" alt="Odczyty BMS w Home Assistant">

## 2. Uruchom Mosquitto

Otwórz Ustawienia. W zależności od wersji szukaj sekcji Aplikacje lub Dodatki.

- Sklep z aplikacjami lub dodatkami — **`Mosquitto broker`**
- Instalacja — **`Zainstaluj i uruchom`**
- Dziennik brokera — **`Sprawdź, czy działa`**

Masz już działający broker? Sprawdź jego adres i port. Zachowaj istniejące połączenia.

<img width="360" src="PLBMS-3-02.png" alt="Uruchom Mosquitto">

## 3. Otwórz swój profil

Zaloguj się jako administrator. W menu bocznym wybierz swoje imię lub zdjęcie na dole listy.

- Menu boczne — **`Twój profil`**
- Ustawienia profilu — **`Tryb zaawansowany`**
- Jeśli jest wyłączony — **`Włącz`**

Tryb zaawansowany pomaga znaleźć kartę Użytkownicy. Włącz go na swoim koncie przed dodaniem konta dla aplikacji.

<img width="360" src="PLBMS-3-03.png" alt="Otwórz swój profil">

## 4. Znajdź listę użytkowników

Wróć do bocznego menu. Otwórz Ustawienia i wybierz Osoby. U góry przejdź do zakładki Użytkownicy.

- Ustawienia — **`Osoby`**
- Zakładka — **`Użytkownicy`**
- Na liście użytkowników — **`Dodaj użytkownika`**

Jeśli konto dla PELE BMS już istnieje, otwórz je i sprawdź jego uprawnienia. Nie twórz drugiego konta o tej samej nazwie.

<img width="360" src="PLBMS-3-04.png" alt="Znajdź listę użytkowników">

## 5. Utwórz konto dla PELE BMS

Wpisz nazwę wyświetlaną, np. PELE BMS. Wybierz login dla aplikacji i ustaw własne, unikalne hasło.

- Nazwa użytkownika — **`mqtt_bms`**
- Hasło — **`••••••••••••••••`**
- Potwierdź to samo hasło — **`••••••••••••••••`**

Zostaw uprawnienia administratora wyłączone. Zapisz konto. Zachowaj login i hasło do wpisania na telefonie.

<img width="360" src="PLBMS-3-05.png" alt="Utwórz konto dla PELE BMS">

## 6. Sprawdź prawa tego konta

Na liście Użytkownicy otwórz konto mqtt_bms. Jeśli Twoja wersja pozwala wybrać grupę, ustaw dostęp do encji tylko do odczytu.

- Konto — **`mqtt_bms`**
- Administrator — **`Wyłączony`**
- Grupa, jeśli dostępna — **`Tylko odczyt`**

Zwykły użytkownik może sterować urządzeniami. Jeśli brakuje grupy tylko do odczytu, nie traktuj konta jako ograniczonego do podglądu.

<img width="360" src="PLBMS-3-06.png" alt="Sprawdź prawa tego konta">

## 7. Użyj tego samego konta w aplikacji

Oficjalny Mosquitto w Home Assistant OS obsługuje konta z HA. W PELE BMS podasz login i hasło utworzone przed chwilą.

- Home Assistant — **`mqtt_bms`**
- PELE BMS · MQTT — **`mqtt_bms`**
- Co robi telefon? — **`Wysyła pomiary do brokera`**

Prawa do encji HA i prawa MQTT są osobne. Broker musi pozwalać telefonowi publikować pomiary i opisy czujników.

<img width="360" src="PLBMS-3-07.png" alt="Użyj tego samego konta w aplikacji">

## 8. Włącz wykrywanie urządzeń

W Ustawieniach otwórz Urządzenia oraz usługi. Jeśli MQTT już działa, sprawdź jego opcje.

- Integracje — **`MQTT`**
- Wykryta integracja — **`Skonfiguruj`**
- Opcje wykrywania MQTT — **`Włącz wykrywanie`**

Pozostaw prefiks homeassistant. Dzięki niemu Home Assistant rozpozna opisy czujników wysłane przez telefon.

<img width="360" src="PLBMS-3-08.png" alt="Włącz wykrywanie urządzeń">

## 9. Wpisz adres brokera

Zatrzymaj odczyt. W Ustawieniach otwórz Home Assistant · MQTT. Podstaw własny adres IP i port brokera.

- Adres brokera i port · przykład LAN — **`192.168.1.50:1883`**
- Login — **`mqtt_bms`**
- Hasło konta z kroku 5 — **`••••••••••••••••`**

Port 1883 bez TLS przesyła hasło jawnie. Używaj go tylko w zaufanej sieci lokalnej. Nie otwieraj portu w internecie.

<img width="360" src="PLBMS-3-09.png" alt="Wpisz adres brokera">

## 10. Dopasuj TLS do brokera

Wybierz jeden wariant zgodny z konfiguracją Mosquitto. Zalecamy połączenie szyfrowane.

- A   /   TLS włączony · przykład — **`mqtt.example.org:8883`**
- B   /   TLS wyłączony · tylko LAN — **`192.168.1.50:1883`**
- Publikacja co — **`2 s`**

Dla TLS użyj własnej nazwy zgodnej z zaufanym certyfikatem. Samo zaznaczenie TLS nie uruchamia go w brokerze.

<img width="360" src="PLBMS-3-10.png" alt="Dopasuj TLS do brokera">

## 11. Sprawdź i zapisz połączenie

Przetestuj dane konta. Po udanym teście zapisz ustawienia i wznów odczyt z BMS.

- 1   /   Połączenie z brokerem — **`Test MQTT`**
- 2   /   Konfiguracja — **`Zapisz`**
- 3   /   Ekran główny — **`Uruchom odczyt`**

Jeśli test się nie uda, sprawdź adres, port, TLS i hasło użytkownika mqtt_bms. Sprawdź też dziennik Mosquitto.

<img width="360" src="PLBMS-3-11.png" alt="Sprawdź i zapisz połączenie">

## 12. Włącz nasłuch wiadomości

Wróć do Ustawień → Urządzenia oraz usługi → MQTT. Otwórz konfigurację integracji.

- Nasłuch tematu · tylko PELE BMS — **`pele_bms/#`**
- Alternatywnie · wszystkie zwykłe tematy — **`#`**
- Po wpisaniu jednego filtra — **`Rozpocznij nasłuch`**

Znak # wybiera tematy do nasłuchu. Nie odświeża danych. Nie wpisuj go w polu publikowania wiadomości.

<img width="360" src="PLBMS-3-12.png" alt="Włącz nasłuch wiadomości">

## 13. Sprawdź, czy dane są świeże

Szukaj kolejnych wiadomości kończących się na /state. Dla czytelności możesz włączyć formatowanie JSON.

- Przykładowy temat — **`pele_bms/demo/state`**
- Fragment JSON · przykład — **`{ "age_s": 1 }`**
- Po sprawdzeniu wiadomości — **`Zatrzymaj nasłuch`**

Sam status online nie potwierdza świeżych pomiarów. Sprawdź, czy pojawiają się nowe wiadomości /state.

<img width="360" src="PLBMS-3-13.png" alt="Sprawdź, czy dane są świeże">

## 14. Otwórz kartę pakietu

W integracji MQTT wybierz urządzenia. Odszukaj nazwę zaczynającą się od PELE i otwórz jej encje.

- Urządzenie · przykład — **`PELE Pakiet 1`**
- Porównaj z telefonem — **`SOC, napięcie i prąd`**
- Masz dane, ale brak encji? — **`Sprawdź wykrywanie MQTT`**

Jeżeli odbierasz /state, sprawdź też nasłuch homeassistant/sensor/#. Szukaj tematów PELE zakończonych na /config.

<img width="360" src="PLBMS-3-14.png" alt="Otwórz kartę pakietu">

[Mosquitto](https://github.com/home-assistant/apps/blob/master/mosquitto/DOCS.md) · [Integracja MQTT](https://www.home-assistant.io/integrations/mqtt/)