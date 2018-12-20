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
**How it works?**
A JavaFX GUI Program extends from javafx.application.Application (Java8) or uses JavaFX library.
The main() method calls the static launch() method with the command line parameters. The launch() method is a static method located in the Application class. This method launches the JavaFX runtime and your JavaFX application.

**What is FXML?**
FXML is an XML-based user interface markup language created by Oracle Corporation for defining the user interface of a JavaFX application. 

**What is a controller in JavaFX?**
That is a class that refers to an FMXL file and uses information from it. The controller class uses a @FXML annotation on some members. The @FXML annotation can be used on fields and methods. It cannot be used on classes and constructors. By using a @FXML annotation on a member, you are declaring that the FXML loader can access the member even if it is private.

**Is a controller part of the MVC pattern?**
Can be:)

**How is text field coded, that if I type and press Enter, my text gets send?**
pokazać w kodzie

**How is my username added to every single message?**
Zobaczyć client initializer:
 void sendMessage(String userInput) {
        out.println(Prefix.CHAT.cipher(name + ": " + userInput));
    }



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
- Maven Assembly Plugin - wtyczka pozwala na budowanie "fat jar", czyli pliku jar z dołączonymi zależnościami od bibliotek zewnętrznych - by działała JavaFX na kompach z Javą wyższą niż 1.8
- JaCoCo - wtyczka do generowania raportów z pokrycia kodu testami (w html, są w katalogu target/site/jacoco) oraz do wymuszania określonego poziomu pokrycia by przeszło budowanie projektu przez Mavena. 

Nasz projekt ma 2 moduły. Używamy:
The plugin management - umożliwia skonfigurowanie wtyczek w projekcie głównym i dziedziczenie tej konfiguracji przez moduły podrzędne.

