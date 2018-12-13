# Nasze serwery
* Pracujemy na dwóch osobnych serwerach wirtualnych OVH. Oba mają 2 GB RAM i 20 GB przestrzeni dyskowej. Na obu jest zainstalowane Ubuntu (18.4 na tym z Jenkinsem, 16.4 na produkcyjnym).
* Pierwszy serwer: na nim jest postawiony Jenkins do ciągłej integracji projektu.
* Drugi serwer: na nim jest działający (oby) serwer aplikacji, wgrywany za pomocą Jenkinsa. Zainstalowany tam jest też Tomcat (po co?).
* Jak są zabezpieczone serwery? - Tomek ma o to pytać
# Jenkins
Program do ciągłej integracji. Organizuje walidację i instalację na serwerze nowych wersji rozwijanego oprogramowania.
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



