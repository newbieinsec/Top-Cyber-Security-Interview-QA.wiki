## Security Analysis

* Terminologia
* Podstawy sieci
* Podstawy systemów operacyjnych
* Podstawy analizy Malware
* Jak analizować ataki (phishing, malware ...)

## Incident Responder

* Procedura Incident Response
* Jak wykrywać i naprawiać konkretne rodzaje ataków (np. golden ticket, phishing itp.)
* Naprawa po Ransomware

## Co to jest ransomware?

Ransomware (zbitka słów ang. ransom „okup” i software „oprogramowanie”) – oprogramowanie, które blokuje dostęp do systemu komputerowego lub uniemożliwia odczyt zapisanych w nim danych (często poprzez techniki szyfrujące), a następnie żąda od ofiary okupu za przywrócenie stanu pierwotnego.
Obecnie znane są trzy różne rodzaje ransomware:

1. Screen-locker - blokuje użytkownikowi dostęp do urządzenia poprzez zablokowanie ekranu. Dosyć irytujący, lecz można się go pozbyć bez płacenia atakującemu, jeśli ofiara posiada wystarczającą wiedzę techniczną.

2. Crypto-ransomware - efektywna odmiana tego oprogramowania z racji tego, że szyfruje lokalne pliki ofiary jak i również pliki w chmurze. Następnie oferuje deszyfrator za uiszczeniem odpowiedniej opłaty, przeważnie oscylującej między $300-$900 dolarów. Ponieważ crypto-ransomware wykorzystuje ten sam typ szyfrowania co oprogramowanie chroniące transakcje bankowe lub wojskową komunikacje, zaszyfrowane pliki są praktycznie nie do odzyskania, bez opłacenia okupu. Rodzina oprogramowania crypto-ransomware jest odpowiedzialna za wyłudzenie ponad miliarda dolarów co roku od ofiar.

3. Disk-encryptor - W odróżnieniu od crypto-ransomware disk-encryptor zaszyfrowuje cały dysk ofiary i nie pozwala na uruchomienie się systemu operacyjnego.

## Jak rozprzestrzenia się Ransomware?

Podszywając się pod fakturę, informacje o dostawie zamówienia lub załączone CV. Często też znajdują się w załącznikach w pieczołowicie wykonanych mailach ze spamem. Kiedy użytkownik otworzy załącznik, rozpoczyna się proces szyfrowania. Kiedy proces szyfrowania dobiegnie końca, ofiara widzi na ekranie powiadomienie z instrukcjami jak zapłacić okup i otrzymać klucz do deszyfracji.

Wdrożenie oprogramowania do pirackiego kontentu możliwego do ściągnięcia z torentów lub stron internetowych warez.

## Znane ataki typu Ransomware

* WannaCry
* NotPetya
* CryptoLocker
* Maktub Locker
* Samas

## Jak działa crypto-ransomware?

Jak działa crypto-ransomware?

Po uruchomieniu szkodliwego pliku wirus tworzy w drzewie rejestru systemowego wpis, dzięki któremu uruchomi się za każdym razem z systemem operacyjnym. Następnie z serwerem kontrolno-zarządzającym (zwanym inaczej jako Command and Control, C&C, C2) nawiązuje połączenie sieciowe, gdzie przekazuje przestępcy informacje, takie jak: publiczny adres IP, lokalizację, wersję systemu operacyjnego.
Zainstalowana na serwerze web aplikacja zarządzająca procesem szyfrowania, przy wykorzystaniu asymetrycznego algorytmu RSA-2048 (jego nazwa pochodzi od nazwisk osób, które opracowały ten algorytm: Ron Rivest, Adi Shamir oraz Leonard Adleman) generuje parę losowych, ale powiązanych ze sobą kluczy – publiczny i prywatny. Ten pierwszy przyporządkowany jest konkretnej maszynie i wysyłany z powrotem do komputera ofiary, natomiast klucz prywatny (tzw. master key), który jest niezbędny do odszyfrowania plików pozostaje na serwerze i zostanie przekazany ofierze dopiero po zapłaceniu okupu. Jednak nikt nie daje gwarancji, że tak się stanie.

Kiedy wymiana kluczy pomiędzy klientem a serwerem dobiegnie końca, crypto-ransomware skanuje podłączone dyski twarde i dyski sieciowe w poszukiwaniu rozszerzeń plików, by następnie zaszyfrować pliki. Szyfrowane są także dane, które synchronizują się z dyskami w chmurze np. Google (Google Drive), Barracuda (Copy), Microsoft (One Drive), co sprawia, że lokalne pliki zsynchronizowane z tymi w chmurze zostaną nadpisane pod zmienioną postacią.
Następnie crypto-ransomware podmienia tapetę systemową, uruchamia proces odpowiedzialny za wyświetlanie komunikatu z instrukcją i oferuje odszyfrowanie danych za pomocą płatności Bitcoin. Dla zachęty, najnowsze odmiany crypto-ransomware (Cryptolocker, Torrentlocker, Teslacrypt, Bittorrentlocker i inne) umożliwiają odszyfrowanie jednego wybranego pliku na stronie w sieci Tor. Do tego celu niezbędna jest przeglądarka Tor Browser. Jeżeli ofiara w wyznaczonym terminie (3 dni) nie zapłaci okupu, cyberprzestępca po raz kolejny wykorzystuje techniki inżynierii społecznej strasząc użytkownika, że klucz prywatny, który jest niezbędny do deszyfracji zostanie permanentnie usunięty.
Niektóre warianty crypto-ransomware, w tym Cryptowall, po zakończeniu procesu szyfrowania zatrzymuje usługę Volume Shadow Copy Service (VSS), która domyślnie działa we wszystkich nowszych wersjach systemu Windows. VSS to nic innego jak „Ochrona systemu”, która tworzy kopię zapasową Windows i pozwala na przywrócenie danych w przypadku awarii komputera.

Pomimo, że samego Cryptolockera stosunkowo łatwo usunąć (wystarczy zainstalować oprogramowanie antywirusowe), to według ekspertów nie ma sposobu ani na odzyskanie plików, które zostały zaszyfrowane algorytmem RSA-2048, ani na pozyskanie klucza prywatnego, który znajduje się na serwerze przestępcy i jest usuwany po określonym czasie.

## Atak DDoS

Rodzaj cyberataku polegający na wykorzystaniu dużych ilości danych w celu zablokowania kanału komunikacji i spowodowania niedostępności usługi lub serwisu. Atakujący przy pomocy swojego sprzętu/serwera kontroluje zainfekowane różnego rodzaju urządzenia (to nie muszą być komputery, mogą być IoT). Wszystkie te urządzenia zaczynają atakować nasz serwer.

## Wirusy

Program stworzony z intencją szkodzenia. Może powodować kradzież, blokadę, zniszczenie informacji, kradzież mocy obliczeniowej.
Przykłady:
* Rootkit 

Definicja rootkita łączy w sobie dwa słowa: “root” oraz “kit”. W systemie UNIX mianem “root” określa się głównego administratora – czyli użytkownika, który posiada pełny, nieograniczony dostęp do systemu. Natomiast “kit” to po prostu zestaw narzędzi. Połączenie tych słów oznacza niezwykle niebezpieczne oprogramowanie, które pozwala hakerowi uzyskać zdalny i trwały dostęp do zainfekowanego komputera oraz instalację na nim różnych narzędzi. Ich celem zwykle jest kradzież danych, a użytkownik najczęściej nie ma pojęcia, że stracił kontrolę nad własnym urządzeniem – dlatego nie można lekceważyć zagrożenia, jakie niosą za sobą rootkity.

Rootkit unika wykrycia, działając podobnie do keyloggerów – stara się zagnieździć jak najgłębiej w systemie i sprytnie ukrywa się przed programami antywirusowymi i innymi zabezpieczeniami. Zwykle zachowuje się jak backdoor, tworząc cyberprzestępcy “niewidzialne drzwi” do systemu ofiary, który może nie tylko instalować w nim dodatkowe komponenty, ale również je usuwać.

Przykłady rootkitów: Necurs, Alueron, ZeroAccess czy też TDSS

* Koń trojański 

Może być programem który wydaje się być na pierwszy rzut oka normalnym programem. Przykładem może być przeglądarka PDF gdzie w trakcie używania normalnie możemy przeglądać pliki ale w tle coś nam się instaluje.

* Keylogger 

Programy które zczytują co robimy na klawiaturze. Są często wykorzystywane jako sposób monitorowania pracowników.

* Bomba logiczna 

Rodzaje wirusów które uruchamiają się w związki z określonym zdarzeniem - data 01.01.2000.

## TLS

TLS to protokół kryptograficzny, który zapewnia kompleksowe bezpieczeństwo danych przesyłanych między aplikacjami przez Internet. Protokół ten przyjęto jako standardowe rozwinięcie protokołu SSL. 

## Phishing

Podszywanie się pod inną osobę/firmę w celu wprowadzenia w błąd odbiorcy.
Rodzaje: spearphishing, whaling
Metody:
1. Socjotechnika - zbieranie informacji, urabianie, podjęcie akcji
2. OSINT (biały wywiad) - zdobywanie informacji z ogólnodostępnych źródeł
3. Catfishing - tworzenie fałszywej tożsamości w celu oszukania potencjalnej ofiary

## Password Sniffing

Metoda podsłuchiwania komunikacji w celu uzyskania określonych informacji, na przykład loginu i hasła. Często używana w publicznych sieciach WiFi gdzie łatwo o nieszyfrowany ruch.

## Cryptojacking

Wykorzystanie mocy obliczeniowej urządzenia ofiary do kopania kryptowalut. Kradzież zasobów obliczeniowych spowalnia inne procesy, zwiększa rachunki za energię elektryczną i skraca żywotność urządzenia. W zależności od tego, jak subtelny jest atak, można zauważyć pewne znaki ostrzegawcze. Jeśli komputer PC lub Mac zwalnia lub używa wentylatora chłodzącego częściej niż zwykle, możesz mieć powody, aby podejrzewać cryptojacking.

## Brute force attack

Rodzaj ataku mający na celu siłowe przełamanie hasła. Możemy wyróżnić kilka rodzajów brute force attack:

* Simple Brute Force Attacks - hacker próbuje zgadnąć login i hasło wykorzystując logikę
* Dictionary Attacks - hacker wybiera konkretne konto/login i próbuje kombinacji różnych znaków
* Hybrid Brute Force Attacks - atak hybrydowy zwykle łączy ataki słownikowe i brute force
* Reverse Brute Force Attacks - jak sama nazwa wskazuje atak rozpoczynamy od znanego nam hasła, które często wypłynęło ze znanych źródeł lub DarkWeb
* Credential Stuffing - jeżeli hacker posiada login i hasło do jednego portalu i próbuje użyć tych danych do innych miejsc

## Atak adwersarski

Polega na niewielkiej zmianie danych wejściowych algorytmu Sztucznej Inteligencji, w wyniku któe zachodzą znaczące zmiany uzyskiwanych rezultatów prowadzące do błędów decyzyjnych.

## SQL Injection

Atakujący wstrzykuje do aplikacji (nieautoryzowany) fragment zapytania SQL. Wstrzyknięcie zazwyczaj możliwe jest z jednego powodu – braku odpowiedniego sprawdzenia (walidacji) parametru przekazanego przez użytkownika.

## Cross Site Scripting (XSS)

Na czym polega istota podatności XSS? Po pierwsze jest to przede wszystkim atak na klienta korzystającego z podatnej webaplikacji (w przeciwieństwie np. do SQL injection, którego głównym celem jest część serwerowa). Po drugie, atak polega na wstrzyknięciu do przeglądarki ofiary fragmentu javascript bądź innego języka skryptowego (np. VBScript), który może być uruchomiony w przeglądarce.

W efekcie, atakujący ma możliwość wykonania dowolnego kodu skryptowego w przeglądarce (nie mylić z uruchomieniem dowolnego kodu w systemie operacyjnym ofiary). W dalszej części tekstu dla uproszczenia będę wspominał tylko o javascript, świadomie pomijając inne możliwości – jak choćby wspomniany vbscript).

Skutki tego typu ataku:

* wykradanie cookies (w tym cookies sesyjnych) – tj. de facto przejęcie (zalogowanej) sesji ofiary,
* dynamiczna podmiany zawartości strony www (np. słynne „this site have beed hacked”),
* uruchomienie keyloggera w przeglądarce,
* hostowanie malware-u z wykorzystaniem zaatakowanej aplikacji (np. poprzez użycie tagu iframe).

Błędy XSS dzielimy na trzy kategorie:

Persistent (inna spotykana nazwa: stored) XSS – najbardziej złowroga odmiana, polegająca na umieszczeniu kodu javascript po stronie serwerowej (stąd nazwa – stored). Przykładowo,  atakujący umieszcza javascript w komentarzu pod postem na blogu (np. komentując ten post ;) a komentarz automatycznie jest wysyłany do moderacji.

Reflected XSS – w tym przypadku kod javascript zaszyty jest w linku, który atakujący przesyła do ofiary. Ofiara po kliknięciu na linka łączy się z aplikacją, przekazując jej nieświadomie fragment HTML zawierający kod wykonujący javascript.  Aplikacja zwraca ofierze (stąd nazwa: reflected) wynik (tj. HTML) zawierający wcześniej podany javascript, powodując wykonanie kodu w przeglądarce.

DOM Based XSS – TBD

## Command Injection
## Local File Inclusion & Remote File Inclusion
## Insecure Direct Object Reference (IDOR)
## Model OSI

1. Aplikacji
2. Prezentacji
3. Sesji
4. Transportowa
5. Sieciowa
6. Łącza danych
7. Fizyczna

## Model TCP/IP

1. Aplikacji
2. Transportowa
3. Internetowa
4. Dostępu do sieci

## Wirus a robak

Jednak tylko robak komputerowy jest w stanie dokonywać tego w sposób samoistny. Wirus potrzebuje natomiast w tym celu innego pliku , który pełni funkcję nosiciela – zazwyczaj w formie pliku wykonywalnego (.exe). 

Robak jest w stanie replikować się i rozprzestrzeniać na inne komputery bez świadomości użytkownika, a nawet jakichkolwiek działań podjętych z jego strony.

Robaki komputerowe oprócz wykorzystywania zasobów sieci i komputerów powodują wiele innych szkód, takich jak m.in.:

rozsyłanie spamu– np. poprzez wysyłanie wiadomości mailowych z adresu użytkownika,
uszkadzanie i usuwanie plików z komputera, a nawet przeprowadzanie pełnego formatu dysku twardego,
przechwytywanie poufnych danych, takich jak loginy, hasła czy numery kart kredytowych,
szyfrowanie plików poprzez wykorzystanie programu [ransomware](https://www.netia.pl/pl/blog/ransomware-co-to-jest) – użytkownik traci wtedy dostęp do systemu, a haker w celu jego odblokowania próbuje wymusić okup,
rozsyłanie [koni trojańskich ](https://www.netia.pl/pl/blog/co-to-jest-trojan-jak-dziala-ten-wirus)oraz oprogramowania szpiegującego typu [spyware](https://www.netia.pl/pl/blog/spyware-co-to-jest).

Z określeniem “wirus komputerowy” spotykasz się prawdopodobnie dość często. Robaki są mniej znane, ale równie groźne. Może się zdarzyć, że w różnorakiej literaturze spotkasz się z określeniami “robak” i “wirus” używanymi zamiennie. To jednak dość duże uogólnienie. Robaki i wirusy różni kilka zasadniczych cech.

Główna cecha różniąca wirusy i robaki to zdolność samoreplikacji. Wirusy nie są samodzielnymi programami, ale fragmentami kodu, które doczepiają się do innych aplikacji. Kiedy uruchomisz zainfekowaną aplikację, uaktywnia się wirus, który może np. spowolnić pracę systemu lub kasować z niego dane. Robaki są samowystarczalne – po instalacji żyją własnym życiem. Potrafią bez Twojej ingerencji replikować się i przemieszczać w Twoim komputerze.

Mówiąc prościej, wirus potrzebuje nosiciela – zwykle pliku lub skryptu, do którego doczepia swój kod. Robak rozprzestrzenia się bez plików – do działania wystarczą mu luki w systemie operacyjnym. Dlatego właśnie tak ważne jest posiadania najnowszego, aktualnego oprogramowania, które jest pozbawione ewentualnych luk.

Viruses, worms, worm viruses? Możesz spotkać się z różnymi kombinacjami nazw. Aby się nie pogubić, pamiętaj – jeśli szkodnik potrafi się samodzielnie replikować i rozprzestrzeniać, to robak.

Robaki przykłady:

* ILOVEYOU
* Pikachu
* Mydoom

## Lateral Movement
## IOC
## Living on the land binary
## Proces winc. Windows ?
## Signature Attack ?
## Behaviour Attack ?
## Cyber kill chain

Cyber Kill Chain ilustruje strukturę skutecznego cyberataku. Rozdziela on i systematyzuje działania atakujących na poszczególne etapy zaczynając od zebrania informacji o celu, przez przygotowanie narzędzi i dostarczenie złośliwego oprogramowania, aż po realizację celu ataku. Pomaga zrozumieć i lepiej przygotować się na kierowane ataki takie jak: kradzież danych, ataki z użyciem złośliwego oprogramowania, czy zaawansowane ataki typu APTs (advanced persistent attacks). Zrozumienie modelu kill chain pozwala zespołom ds. bezpieczeństwa IT wdrożyć strategie i technologie mające na celu przerwanie łańcucha, a tym samym uniemożliwienie realizacji ataku. 

## MITRE ATT&CK (Adversarial Tactics, Techniques and Common Knowledge)