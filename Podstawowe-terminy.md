# Nasze serwery
* Pracujemy na dwóch osobnych serwerach wirtualnych OVH. Oba mają 2 GB RAM i 20 GB przestrzeni dyskowej. Na obu jest zainstalowane Ubuntu (16.4 na tym z Jenkinsem, 18.4 na produkcyjnym).
* Pierwszy serwer: na nim jest postawiony Jenkins do ciągłej integracji projektu.
* Drugi serwer: na nim jest działający (oby) serwer aplikacji, wgrywany za pomocą Jenkinsa. 
* Jak są zabezpieczone serwery? - Firewall
# Jenkins
Program do ciągłej integracji. Organizuje walidację i instalację na serwerze nowych wersji rozwijanego oprogramowania.

Wtyczki z których korzystamy (poza wbudowanymi):
- Build Timeout
- Copy Artifact Plugin
- Publish over SSH

Jak to narazie chodzi:
1. Battleship jar:
- wyłącza apkę serwerową 
- usuwa ją
- pobiera repozytorium z gita z mastera
- mvn clean install
- kopiuje apkę serwerową na serwer z tomcatem
- archiwizuje plik klienta u siebie (jenkins)
- odpala battleship run i battleship client
2. Battleship run
- odpala na serwerze tomcata skrypt który odpala apkę serwerową (java -jar ...)
3. Battleship client
- usuwa starego klienta z serwera tomcata
- kopiuje plik klienta na serwer tomcata (skąd można go pobrać przez naszą stronę)

# JavaFX
Jest to zbiór grafik i pakietów multimedialnych, które umożliają deweloperom m.in. projketowanie, tworzenie, testowanie, debugowanie i wdrażanie aplikacji klienckich, które działają konsekwentnie na różnych platformach. Oracle oświadczyło, że od Javy 8 staje się to rekomendowana biblioteka tworzenia graficznego interfejsu użytkownika (wcześniej był to Swing i AWT). JavaFX była dostępna w Javie już wcześniej, jednak dopiero w wersji 8 weszła do zestawu bibliotek podstawowych. Podstawowym narzędziem do tworzenia aplikacji w Javie FX jest Scene Builder, który w łatwy i przyjemny sposób pomaga stworzyć graficzny interfejs, tworzy plik fxml z ustawieniami oraz klasę obsługującą zdarzenia (np. naciśnięcie przycisku).
# Gniazda sieciowe
Gniazdo jest punktem końcowym dwukierunkowej komunikacji pomiędzy odległymi procesami.
Komunikacja: 
- gniazdo serwera - uruchomione na komputerze/serwerze o danym IP, ustawione na konkretnym porcie czeka na klienta, który spróbuje się połączyć
- gniazdo klienta - nawiązuje połączenie z gniazdem serwera znając jego adres (IP) oraz port. 
Po udanej próbie połączenia serwera wiąże gniazdo klienta ze swoim portem. Od tej pory gniazdo klienta oraz serwera mogą czytać/pisać do siebie

Implementacja w naszej aplikacji korzysta z biblioteki java.net z jej niskopoziomowej części, a mianowicie:
- Socket - gniazdo klienta

 konstruktor: **Socket(String host, int port)**

 utworzenie strumienia wejścia/wyjścia: **getInputStream() / getOutputStream()**

- ServerSocket - gniazdo serwera
 
 konstruktor: **ServerSocket(int port)**

 akceptowanie próby nawiązania połączenia przez klientów: **accept()**
# Maven
Maven to narzędzie automatyzujące budowę oprogramowania. Poszczególne funkcje Mavena realizowane są poprzez wtyczki, które są automatycznie pobierane przy ich pierwszym wykorzystaniu. Plik określający sposób budowy aplikacji nosi nazwę POM-u (ang. Project Object Model).

Fazy domyślnego (default) cyklu życia:

- validate – sprawdza poprawność projektu;
- compile – kompiluje kod źródłowy;
- test – wykonuje testy jednostkowe;
- package – pakuje skompilowany kod w paczki dystrybucyjne (np. Jar, war);
- integration-test – deployuje paczkę w środowisku testów integracyjnych;
- verify – sprawdza poprawność paczki;
- install – umieszcza paczkę w lokalnym repozytorium aby mogła być używana przez inne moduły;
- deploy – umieszcza (publikuje) paczkę w zdalnym repozytorium.

Wtyczki, których używamy:
- Maven Enforcer Plugin - wtyczka, która zapewewnia kontrolę nad pewnymi ograniczeniami środowiskowymi, takimi jak wersja Mavena, JDK czy rodzina systemu operacyjnego.
- Maven Compiler Plugin - wtyczka używana do kompilowania projektu.
- Maven Resources Plugin - wtyczka, która obsługuje kopiowanie zasobów projektu do katalogu wyjściowego. (2 rodzaje zasobów główne i testowe)
- Maven Surefire Plugin - wtyczka używana podczas fazy testowej cyklu budowy w celu wykonania testów jednostkowych aplikacji. Generuje raporty w dwóch różnych formatach plików: txt i xml.
- Maven JAR plugin - wtyczka zapewna możliwość budowania plików JAR.

Nasz projekt ma 2 moduły. Używamy:
The plugin management - umożliwia skonfigurowanie wtyczek w projektcie głównym i dziedziczenie tej konfiguracji przez moduły podrzędne.

