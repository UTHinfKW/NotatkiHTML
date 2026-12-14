## title: Cyberbezpieczeństwo – Kompletny Podręcznik

tags: \[cyberbezpieczenstwo, informatyka, NIS2, KSC, sieci, kryptografia\]

# Cyberbezpieczeństwo – Kompletny Podręcznik

> **Opracowanie i weryfikacja:** Materiał opracowano na podstawie załączonych plików (notatki zbiorcze, OCR slajdów, transkrypcje wykładów `cyberwyk.txt`, `cyberwyk2.txt`, `cyberwyk3.txt`, `cyberwyk4.txt` oraz informacje programowe z karty przedmiotu) przy zachowaniu pełnej szczegółowości oraz weryfikacji faktów prawnych, historycznych i technicznych w wiarygodnych źródłach.

## Wprowadzenie do cyberbezpieczeństwa i podstawowe pojęcia

### Definicja cyberbezpieczeństwa i triada CIA

**Cyberbezpieczeństwo** w ujęciu wykładowym oznacza **akceptowalny stopień (poziom) bezpieczeństwa w sferze cyber** (cyberprzestrzeni), odnoszący się do ochrony informacji oraz systemów informatycznych i teleinformatycznych.

Na wykładzie wielokrotnie podkreślano fundamentalną zasadę inżynierską:

* **Nie istnieją systemy w pełni (w 100%) bezpieczne** – istnieją jedynie systemy i rozwiązania bezpieczne **na poziomie akceptowalnym** dla organizacji lub właściciela zasobów.

* Jeśli aktualny poziom bezpieczeństwa jest **nieakceptowalny**, należy wdrażać odpowiednie działania i zabezpieczenia, co wiąże się z ponoszeniem kosztów.

* Samo prawo lub same procedury nie wystarczą, a sama technika bez procedur, organizacji i wiedzy też nie daje pełnego efektu – cyberbezpieczeństwo wymaga **połączenia aspektów technicznych, organizacyjnych, proceduralnych i prawnych**.

**Triada CIA** obejmuje trzy kluczowe atrybuty bezpieczeństwa informacji:

1. **Poufność (*Confidentiality*)** – zapewnienie, że dostęp do informacji mają wyłącznie osoby lub podmioty upoważnione oraz że treść jest chroniona przed nieuprawnionym ujawnieniem lub odczytem.

2. **Integralność (*Integrity*)** – zapewnienie, że dane oraz procesy są kompletne, rzetelne i nienaruszone oraz że nie uległy nieuprawnionej modyfikacji, zniekształceniu czy zniszczeniu.

3. **Dostępność / dyspozycyjność (*Availability*)** – zapewnienie uprawnionym osobom i systemom terminowego, ciągłego i niezawodnego dostępu do zasobów oraz informacji w wymaganym czasie.

### Złote myśli Adiego Shamira i ekonomika bezpieczeństwa

Adi Shamir (współtwórca kryptograficznego algorytmu RSA oraz schematu podziału sekretu *Shamir's Secret Sharing*) sformułował dwie kluczowe tezy dotyczące bezpieczeństwa:

> *„Nie ma systemów całkowicie bezpiecznych, są tylko różne stopnie zagrożenia.”*

> *„Aby zmniejszyć zagrożenie o połowę, trzeba podwoić koszty.”*

**Wnioski dla inżyniera i kadry zarządzającej:**

* Zawsze pozostaje tzw. **ryzyko rezydualne** (szczątkowe), którego nie da się całkowicie wyeliminować.

* Koszt zabezpieczeń musi być analizowany w relacji do wartości chronionych zasobów, wagi ryzyka oraz obowiązujących wymogów prawnych i branżowych.

* W sytuacjach nieakceptowalnego ryzyka należy podjąć działania, mając świadomość rosnących nakładów finansowych, organizacyjnych i czasowych.

### Cztery pojęcia podstawowe (ze slajdów i wykładu)

| Pojęcie | Definicja (slajdy i wykład) | Rola i kontekst praktyczny | 
| ----- | ----- | ----- | 
| **Atak na bezpieczeństwo** | Jakiekolwiek działanie, które narusza bezpieczeństwo informacji należących do firm lub instytucji. | Zdarzenie lub działanie naruszające (lub zmierzające do naruszenia) poufności, integralności lub dostępności zasobów informacyjnych. | 
| **Mechanizm zabezpieczający** | Rozwiązanie przeznaczone do wykrywania, zapobiegania i likwidowania skutków ataku. | Konkretne narzędzie, funkcja lub środek (np. zapora sieciowa, *IPS*, szyfrowanie, *IPsec/SSL VPN*, uwierzytelnianie, kopie zapasowe, kontrola dostępu). | 
| **Usługa ochrony** | Działanie zwiększające bezpieczeństwo systemów informatycznych z użyciem mechanizmów zabezpieczających. | Określa konkretną właściwość lub gwarancję bezpieczeństwa świadczoną przez system/komunikację (np. poufność, uwierzytelnianie, integralność, niezaprzeczalność). | 
| **Polityka bezpieczeństwa** | Opisany w sposób całościowy model wdrażania i użytkowania systemu bezpieczeństwa w przedsiębiorstwie lub instytucji („sposób działania, który ma poprawić bezpieczeństwo”). | Określa zasady, zakres ochrony, role i odpowiedzialności, procedury reagowania oraz reguły bezpiecznego korzystania z zasobów. | 

**Klasyfikacja mechanizmów zabezpieczających według funkcji:**

* **Zapobiegawcze** – utrudniają lub uniemożliwiają wystąpienie ataku/incydentu (np. zapora sieciowa, *IPS*, kontrola dostępu, segmentacja sieci, *MFA*, *hardening*).

* **Wykrywające** – pozwalają rozpoznać atak, anomalie lub naruszenie (np. *IDS*, *SIEM*, analiza logów, skanowanie podatności, narzędzia do przechwytywania i analizy pakietów).

* **Korygujące** – ograniczają skutki zdarzenia i przywracają sprawność (np. odtwarzanie danych z kopii zapasowych, izolacja zainfekowanego elementu, przełączenie na ośrodek rezerwowy).

### Plan wykładu i etapy omawiane na zajęciach

Na slajdach wyodrębniono następujący plan wykładu:

1. **Wstęp** (pojęcia podstawowe, triada CIA, usługi ochrony, polityka bezpieczeństwa, regulacje i strategie).

2. **Zagrożenia bezpieczeństwa w sieciach komputerowych** (klasyfikacje, klasy infrastruktury, skutki biznesowe, zagrożenia transmisji sieciowej, źródła i metody ataków).

3. **Metody zapewnienia bezpieczeństwa danych** (m.in. mechanizmy protokołowe/komunikacyjne, kody bezpieczeństwa, funkcje skrótu, szyfrowanie, środki zapobiegawcze i fazy inicjatywy).

4. **Modele bezpieczeństwa** (m.in. ogólny model ochrony danych w sieci komputerowej: komunikujące się hosty, zapory sieciowe, zaufana strona trzecia oraz podmiot atakujący/zakłócający; pełne rozwinięcie zapowiedziane na kolejne zajęcia).

## Usługi ochrony (7 usług)

Na wykładzie omówiono **7 usług ochrony** w dwóch grupach slajdowych:

| Lp. | Usługa ochrony | Angielski odpowiednik | Definicja i cel (wg slajdów i wykładu) | Przykładowe mechanizmy i zastosowania | 
| ----- | ----- | ----- | ----- | ----- | 
| 1 | **Poufność danych** | *Confidentiality* | Przekształca dane w taki sposób, aby nie mogły zostać odczytane przez inną osobę poza właściwym odbiorcą; utrudnia osobom zewnętrznym zapoznanie się z treścią. | Szyfrowanie (np. algorytmy symetryczne jak AES, szyfrowanie asymetryczne, protokoły TLS/IPsec ESP, szyfrowanie nośników). | 
| 2 | **Kontrola dostępu** | *Access control* | Zapewnia, aby dostęp do źródła informacji/zasobu był kontrolowany w ten sposób, żeby tylko uprawnieni użytkownicy mogli z niego korzystać. | Listy kontroli dostępu (ACL), modele DAC/MAC/RBAC, strefy fizyczne, blokady portów/nośników, ewidencja uprawnień. | 
| 3 | **Uwierzytelnianie** | *Authentication* | Zapewnia możliwość sprawdzenia, czy komunikujące się strony lub użytkownicy są rzeczywiście tymi, za których się podają. | Hasła, kody/PIN, tokeny, certyfikaty, biometria, uwierzytelnianie wieloskładnikowe (MFA). | 
| 4 | **Integralność** | *Integrity* | Zapewnia, że dane zawarte w systemie lub przesyłane przez sieć nie będą zmienione, podmienione ani przekłamane. | Funkcje skrótu (*hash*, np. SHA-2, SHA-3), HMAC, podpisy cyfrowe, kody nadmiarowe/kody bezpieczeństwa. | 
| 5 | **Niezaprzeczalność** | *Non-repudiation* | Dostarcza dowody, że dane przesyłane zostały faktycznie nadane przez nadawcę bądź też odebrane przez odbiorcę. | Podpis cyfrowy, infrastruktura klucza publicznego (PKI), wiarygodne dzienniki zdarzeń/znaczniki czasu. | 
| 6 | **Dystrybucja kluczy** | *Key management* | Zapewnia poprawną dystrybucję kluczy oraz gwarantuje, że klucze, jakie posiadają użytkownicy, są ważne. | Protokoły wymiany/uzgadniania kluczy (np. Diffie-Hellman, IKEv2), urzędy certyfikacji (CA), mechanizmy weryfikacji ważności/unieważniania kluczy (CRL/OCSP). | 
| 7 | **Dyspozycyjność** | *Availability* | Zapewnia uprawnionym osobom możliwość ciągłego korzystania z zasobów systemu w dowolnym (wymaganym) czasie. | Redundancja sprzętu i łączy, klastry wysokiej dostępności (HA), ośrodki zapasowe, kopie zapasowe, ochrona przed DoS/DDoS. | 

### Porównanie: poufność a integralność (jak odróżniać na kolokwium/teście)

* **Poufność:** nie pozwalamy osobom nieuprawnionym **przeczytać** wiadomości (chronimy przed ujawnieniem treści).

* **Integralność:** nie pozwalamy na **zmianę (modyfikację) treści** – nawet jeśli wiadomość nie wymaga tajności lub ktoś może ją odczytać, każda zmiana musi być niemożliwa lub wykrywalna. W wielu zastosowaniach kluczowa jest właśnie ochrona przed zmianą treści, a nie utajnienie samej wiadomości przed odczytem.

* **Funkcja skrótu (*hash*) pobieranego pliku:** przy pobieraniu pliku z sieci często podawany jest obok niego skrót (*hash*). Pełni on rolę „pieczątki”: zmiana w pliku powoduje zmianę wartości skrótu. Odbiorca wyznacza skrót z pobranego pliku i porównuje go z podanym – zgodność potwierdza, że plik nie uległ modyfikacji lub uszkodzeniu (zarówno w wyniku błędów transmisji, jak i celowej ingerencji).

### Kontrola dostępu, higiena haseł i rejestracja w praktyce

* **Polityka i higiena haseł:** wymuszanie długich haseł (np. hasło 16-znakowe w systemie uczelnianym) ma sens wtedy, gdy użytkownik potrafi je stosować bezpiecznie. Zapisanie hasła na karteczce przyklejonej na blacie lub w widocznym miejscu sprawia, że każdy wchodzący do pomieszczenia może z niego skorzystać. To przykład **problemu edukacji i świadomości**, a nie ułomności samej techniki.

* **Bezpieczeństwo stanowisk i rejestracja zdarzeń:** monitory na stanowiskach obsługi powinny być ustawione tak, aby osoby postronne/klienci nie widziały zawartości ekranów i poufnych danych. W miejscach operacyjnych (np. w bankowości/kasach) stosuje się także monitoring i rejestrowanie przebiegu operacji – pozwala to obiektywnie wyjaśniać ewentualne reklamacje lub zarzuty (np. dotyczące wypłaconych kwot czy przebiegu transakcji).

## Dlaczego cyberbezpieczeństwo jest ważne? Przykłady, statystyki i komentarze z wykładu

### Przykłady i statystyki ze slajdów (wraz z weryfikacją wiarygodnych źródeł)

1. **Robak Sobig (2003) – wariant Sobig.F:**

   * **W materiale wykładowym:** przywołano straty na poziomie **38,5 mld USD** oraz rolę robaka jako zagrożenia sieciowego/pocztowego.

   * **Weryfikacja źródłowa:** W sierpniu 2003 r. pojawił się wariant *Sobig.F* – jeden z najszybciej rozprzestrzeniających się robaków rozsyłanych pocztą elektroniczną (wykorzystujący własny silnik SMTP i załączniki e-mail) oraz umożliwiający budowanie sieci zainfekowanych komputerów (*botnet*). W analizach rynkowych z okresu epidemii złośliwego oprogramowania w 2003 r. (m.in. raporty branżowe analityków bezpieczeństwa dla ówczesnej fali szkodliwego oprogramowania) wskazywano wielomiliardowe szacunki kosztów gospodarczych (obejmujące przestoje, utratę wydajności i koszty obsługi), przy czym konkretne kwoty przypisywane pojedynczym wariantom różnią się w zależności od przyjętej metodologii i zakresu ujętych strat.

2. **Spam i wirusy w poczcie elektronicznej (97% spamu, 0,1% wirusów – wg *Softscan*):**

   * Na slajdzie przytoczono dane wskazujące, że **97% wiadomości e-mail stanowi spam**, a **0,1% zawiera wirusy** (źródło: *Softscan*).

   * **Weryfikacja / kontekst:** Dane te ilustrują skalę niechcianego i szkodliwego ruchu w poczcie elektronicznej w okresie ich publikacji. Współczesne udziały spamu i złośliwych załączników zmieniają się w czasie wraz ze zmianami technik wysyłkowych oraz stosowaniem mechanizmów uwierzytelniania domen i filtrowania (m.in. SPF, DKIM, DMARC, analiza behawioralna).

3. **Utrata urządzeń przenośnych na lotniskach w Wielkiej Brytanii (\~8500 rocznie):**

   * Slajd wskazuje na ok. **8500 telefonów, laptopów i urządzeń PDA** gubionych każdego roku na lotniskach w Wielkiej Brytanii.

   * **Wniosek praktyczny:** Zagubienie lub kradzież sprzętu bez szyfrowania dysków (*FDE*), silnego uwierzytelniania, blokady sesji i zdalnego czyszczenia może skutkować ujawnieniem danych osobowych, tajemnic przedsiębiorstwa, dokumentacji projektowej czy danych logowania.

4. **Serwisy społecznościowe a kradzież danych i *phishing* (przykład *Nasza-Klasa.pl*):**

   * Serwisy społecznościowe gromadzą duże ilości danych osobowych, zdjęć i informacji o relacjach, które mogą być wykorzystywane w przestępstwach (np. w *phishingu* i atakach socjotechnicznych).

   * Wykładowca zwrócił uwagę na istotny mechanizm rynkowy: **właściciele serwisów społecznościowych się zmieniają**, a użytkownicy przekazują tam dane często bezrefleksyjnie.

5. **Ataki cybernetyczne na Estonię (2007 r.):**

   * **W materiale wykładowym:** zmasowane ataki na serwery w Estonii w 2007 r. po konflikcie dyplomatycznym z Rosją.

   * **Weryfikacja źródłowa:** Wiosną 2007 r. (głównie od końca kwietnia do maja 2007 r.), po napięciach dyplomatycznych i sporze wokół przeniesienia pomnika Brązowego Żołnierza w Tallinnie, Estonia doświadczyła zmasowanych ataków **DoS / DDoS** skierowanych m.in. przeciwko instytucjom państwowym, parlamentowi, bankom, mediom i infrastrukturze sieciowej/DNS. Wydarzenia te przyspieszyły rozwój zdolności cyberobrony i współpracy międzynarodowej, w tym powstanie w Tallinnie **NATO Cooperative Cyber Defence Centre of Excellence (CCDCOE)**.

6. **Ataki w USA, m.in. na Google (2009 r. – Operacja Aurora):**

   * **W materiale wykładowym:** ataki na serwery w USA (m.in. Google) w 2009 r.

   * **Weryfikacja źródłowa:** **Operacja Aurora** (*Operation Aurora*) to zaawansowana kampania typu **APT** (*Advanced Persistent Threat*) z drugiej połowy 2009 r. (publicznie ujawniona przez Google w styczniu 2010 r.). Atakujący wykorzystywali m.in. nieznaną wcześniej podatność typu *zero-day* w przeglądarce Microsoft Internet Explorer w celu uzyskania dostępu do systemów w Google oraz kilkudziesięciu innych organizacjach (m.in. z branży technologicznej i obronnej), z głównym celem kradzieży własności intelektualnej (m.in. kodu źródłowego) oraz uzyskania dostępu do wybranych kont.

### Komentarze, przykłady i obserwacje z wykładu

* **Media społecznościowe, OSINT i AI:** Wykładowca przywołał relację dotyczącą skuteczności irańskich uderzeń na obiekty/bazy związane z USA, wiążąc ją m.in. z analizą informacji publikowanych w mediach społecznościowych przez personel (zdjęcia, aktywność, lokalizacje) wspomaganą przez sztuczną inteligencję. To przykład wykorzystania jawnych danych (OSINT) i przetwarzania dużych zbiorów informacji do identyfikacji celów. (Ze względu na charakter relacji wykładowej przed cytowaniem w opracowaniach zaleca się weryfikację źródeł pierwotnych).

* **Wywiad i podsłuchy między państwami:** Nawet państwa sojusznicze prowadzą działalność wywiadowczą (przywoływano głośne doniesienia o podsłuchach w Europie, w tym dotyczących kanclerz Angeli Merkel). Jednocześnie dominacja dużych korporacji (m.in. amerykańskich) w obszarze systemów operacyjnych, chmury i mediów społecznościowych oznacza, że globalna infrastruktura i platformy są współdzielone przez wiele państw i użytkowników.

* **Hasło zapisane na karteczce w bazie wojskowej:** Przykład z materiału wideo pokazujący karteczkę z napisem „hasło do wiki” w bazie wojskowej ilustruje, jak błąd ludzki i brak kultury bezpieczeństwa potrafią zniweczyć zabezpieczenia techniczne.

* **Publiczne sieci Wi-Fi (np. w hotelach):** Korzystanie z otwartych lub hotelowych sieci Wi-Fi wiąże się z ryzykiem (podsłuch, przechwycenie ruchu, fałszywe punkty dostępowe). Należy rozważać, jakie dane się przesyła i z jakich usług korzysta.

* **Zależność od usług chmurowych i sieciowych (awaria Microsoftu):** Wykładowca wspomniał dużą awarię związaną z usługami/infrastrukturą Microsoftu (relacjonowaną jako zdarzenie z 12/13 listopada) jako przykład skali uzależnienia współczesnych systemów i użytkowników od zewnętrznych dostawców usług sieciowych i chmurowych.

* **Kopie zapasowe (*backup*):** Wykładowca opisał własne doświadczenie z uszkodzeniem dysku przenośnego i czasochłonnym odtwarzaniem danych – z wyraźnym zaleceniem tworzenia kopii zapasowych (najlepiej na więcej niż jednym nośniku i z zachowaniem zasad bezpieczeństwa).

* **Ochrona danych osobowych i odpowiedzialność prawna:** Wskazywano, że za nieuprawnione ujawnienie lub wyciek danych wrażliwych / osobowych grożą surowe konsekwencje prawne (w tym odpowiedzialność karna, w tym kara pozbawienia wolności w przypadkach przewidzianych przepisami). Na uczelni nie wolno publikować zestawień ocen z imieniem i nazwiskiem – stosuje się numery indeksu/albumu (dane mniej wrażliwe w tym kontekście). Udostępnianie danych podmiotom zewnętrznym wymaga odpowiednich umów, gwarancji ochrony oraz klauzul odpowiedzialności/kar umownych.

## Dlaczego cyberbezpieczeństwo dotyczy sieci? (Wprowadzenie techniczne)

### Ewolucja systemów i powszechność usług sieciowych

* Pierwsze systemy operacyjne nie miały wbudowanych usług sieciowych. System **UNIX** posiadał je od początku, natomiast wczesne wersje **Windows** (np. Windows 3.11) nie miały rozbudowanej obsługi sieciowej – funkcje sieciowe rozwijano później, czerpiąc z wzorców i rozwiązań uniksowych.

* Kolejne rewolucje przemysłowe (czwarta rewolucja przemysłowa / Przemysł 4.0, a w dyskusjach również koncepcje Przemysłu 5.0) sprawiły, że usługi są świadczone online i opierają się na sieciach komputerowych, protokołach oraz integracji z nowymi technologiami (w tym AI).

* System całkowicie odizolowany od sieci zewnętrznych („wyspowy”, np. wyłącznie lokalny intranet bez Internetu) analizuje się zupełnie inaczej niż system włączony do globalnej sieci. Dziś jednak nawet infrastruktura krytyczna i podmioty kluczowe działają z wykorzystaniem usług sieciowych, co rodzi nowe zagrożenia.

### Zagrożenia w wymianie informacji w sieci („telegramy” / pakiety)

Gdy w sieci przesyłamy porcje danych (na wykładzie określane jako **telegramy**), w trakcie transmisji i przetwarzania mogą wystąpić różne zagrożenia i zakłócenia:

* **Przerwanie / skasowanie** komunikatu (informacja nie dociera do adresata),

* **Opóźnienie** w odebraniu komunikatu,

* **Zmiana kolejności** komunikatów,

* **Uszkodzenie** komunikatu (np. w wyniku zakłóceń transmisji lub awarii),

* **Przechwycenie** komunikatu (np. w celu zapoznania się z treścią – zagrożenie poufności),

* **Modyfikacja** komunikatu (przechwycenie, zmiana treści i przekazanie dalej – zagrożenie integralności),

* **Powtórzenie (*replay*)** – ponowne wysłanie przechwyconego komunikatu,

* **Podrobienie / maskarada** – wysłanie komunikatu przez nieautoryzowanego nadawcę podszywającego się pod inny podmiot.

### Podstawowe mechanizmy przeciwdziałania w transmisji i oprogramowaniu

Tworząc oprogramowanie lub systemy (szczególnie dla obszarów krytycznych, np. transportu kolejowego), nie można bezkrytycznie opierać się wyłącznie na tym, co domyślnie zapewnia protokół sieciowy/transportowy (np. TCP/IP). Wśród podstawowych mechanizmów przeciwdziałania wymieniono:

1. **Numerowanie komunikatów („telegramów”)** – ułatwia kontrolę kolejności, wykrywanie braków i duplikatów.

2. **Znaczniki czasu (*timestamps*) i synchronizacja czasu** – oparcie na wiarygodnym źródle czasu (np. wzorzec czasu / kwarc / synchronizacja) oraz zdefiniowanie **maksymalnego czasu oczekiwania** pomaga ocenić aktualność komunikatu i przeciwdziałać powtarzaniu starych wiadomości.

3. **Identyfikatory nadawcy i odbiorcy** (także jako dodatkowa/nadmiarowa informacja weryfikacyjna).

4. **Potwierdzenia odbioru komunikatów** – informowanie nadawcy o odebraniu danych.

5. **Procedury uwierzytelniania i autoryzacji**.

6. **Kody bezpieczeństwa (kody nadmiarowe)** – np. wyznaczenie krótkiego skrótu funkcji skrótu i zabezpieczenie go (np. zaszyfrowanie samego skrótu lub zastosowanie mechanizmu opartego na kluczu): pozwala odbiorcy wykryć modyfikację komunikatu. Szyfrowanie wyłącznie skrótu jest szybsze niż szyfrowanie całej wiadomości, natomiast szyfrowanie całej wiadomości chroni zarówno poufność, jak i integralność, ale wiąże się z większym narzutem czasowym/obliczeniowym.

### Kompromisy w systemach czasu rzeczywistego i zakłócenia geolokalizacji

* W systemach krytycznych **czasu rzeczywistego** (np. sterowanie procesami, transport, systemy nawigacyjne/obronne) każdy dodatkowy narzut czasowy (np. pełne szyfrowanie przy bardzo krótkich oknach czasowych) musi być oceniony pod kątem zachowania sterowalności i terminowości działania.

* Podkreślano również znaczenie norm branżowych (np. w kolejnictwie dla systemów sterowania i transmisji) oraz niezależnej weryfikacji/odbioru systemów, a także podziału ról przy wytwarzaniu i weryfikacji oprogramowania (oddzielenie osób tworzących kod od osób weryfikujących).

* W kontekście systemów geolokalizacyjnych (np. GPS, GLONASS, systemy europejskie czy chińskie) oraz układów sterowania wskazywano na podatność sygnałów nawigacyjnych na zakłócenia (**zagłuszanie / *jamming***) lub fałszowanie/przekłamywanie pozycji (**fałszowanie sygnału / *spoofing***), a także na konieczność stosowania dodatkowych metod określania położenia lub rozwiązań nieopierających się wyłącznie na geolokalizacji (np. tam, gdzie wymagana jest wysoka precyzja, jak w sterowaniu ruchem kolejowym).

## Klasyfikacja zagrożeń i skutki dla organizacji

### Podział ogólny zagrożeń (wg slajdów i wykładu)

1. **Zamierzone (aktywne)** – działania z premedytacją, świadomie wykraczające poza obowiązki lub naruszające zasady: hakerzy, szpiedzy, osoby o poglądach antysystemowych, wandalizm, terroryzm, sabotaż itp.

2. **Losowe (pasywne) wewnętrzne** – niezamierzone błędy ludzi, zaniedbania użytkowników/administratorów, defekty sprzętu lub oprogramowania, zniekształcenie albo utrata informacji itp.

3. **Losowe (pasywne) zewnętrzne** – czynniki zewnętrzne i środowiskowe, na które organizacja ma ograniczony wpływ: temperatura, wilgotność, zanieczyszczenie powietrza, zakłócenia źródła zasilania, wyładowania atmosferyczne, klęski żywiołowe i katastrofy środowiskowe.

*(W ujęciu bezpieczeństwa sieciowego wyróżnia się ponadto **ataki pasywne** – np. podsłuch i analiza ruchu, trudne do wykrycia, przed którymi chroni m.in. szyfrowanie – oraz **ataki aktywne** – np. modyfikacja danych, podszywanie się, powtarzanie, odmowa usługi DoS – gdzie celem jest szybkie wykrycie i odtworzenie sprawności).*

### Zagrożenia według klas infrastruktury

| Klasa zagrożenia | Ryzyko pasywne (losowe) | Ryzyko aktywne (zamierzone) | 
| ----- | ----- | ----- | 
| **Farma serwerów, centrum informatyczne** | Kataklizmy (pożar, powódź); awaria infrastruktury technicznej. | Podpalenie; sabotaż; odcięcie zasilania. | 
| **Infrastruktura teleinformatyczna** | Błędy przesyłania lub adresowania; zniszczenie elementów sieci teleinformatycznych. | Podsłuch linii; modyfikacja przesyłanych danych; celowe uszkodzenie. | 
| **Nośniki danych** | Uszkodzenie nośnika danych; zniszczenie danych elektrycznością statyczną lub polem magnetycznym; uszkodzenie nośnika z powodu starości. | Kradzież nośników; podmiana nośnika; kopiowanie nośnika w celu analizy danych. | 

### Zagrożenia według kryteriów biznesowych (skutki dla organizacji)

* **Bezpośrednie straty finansowe** (np. utrata przewagi/dominującej technologii, *know-how*, koszty odtworzenia, utrata wpływów),

* **Pośrednie straty finansowe** (np. koszty sądowe, sankcje i kary prawne),

* **Utrata prestiżu, wiarygodności, klientów i kontrahentów** (oraz konieczność ponownego budowania marki),

* **Przerwa w pracy, utrata sprzętu, dezorganizacja, załamanie działalności**,

* **Konieczność wymiany oferowanych produktów** (lub ponownego wprowadzania produktów na rynek),

* **Konieczność zmiany konfiguracji systemu komputerowego**,

* **Wzrost składek ubezpieczeniowych** (wobec wzrostu postrzeganego ryzyka),

* **Ucieczka kadry** (w tym odpływ specjalistów).

## Źródła i metody cyberataków

### Główne źródła cyberataków (wg wykładu)

1. **Niezadowoleni pracownicy** – osoby zatrudnione lub odchodzące z organizacji; mogą posiadać dostęp do systemów lub zasobów (zarówno osoby o niższych uprawnieniach, jak i eksperci). Kluczowe jest ścisłe ewidencjonowanie dostępów oraz ich niezwłoczne odbieranie przy odejściu pracownika (we współpracy z działem kadr/HR).

2. **Hakerzy** – osoby lub grupy motywowane m.in. chęcią sprawdzenia się, budowania własnej marki/reputacji/ego albo osiągnięciem korzyści finansowych.

3. **Państwa i struktury rządowe / grupy wspierane przez państwa** – wyspecjalizowane, dobrze finansowane zespoły działające w celach geopolitycznych, wywiadowczych, wywoływania zamieszania lub pozyskiwania środków/wpływów (wskazywano m.in. na aktywność państw takich jak Korea Północna czy inne mocarstwa w rywalizacji międzynarodowej).

4. **Oszuści / grupy wyłudzające środki i dane** – np. podszywanie się pod osoby lub instytucje w celu wymuszenia płatności/przelewów czy przejęcia danych logowania (wskazywano m.in. na ryzyka w rozliczeniach elektronicznych/fakturowaniu, np. tam gdzie łatwo ustalić identyfikatory podmiotów lub gdy pojawiają się fałszywe/nieuprawnione obciążenia).

5. **Administratorzy sieci** – paradoksalnie mogą być źródłem zagrożenia zarówno przez nieumyślne zaniedbanie/błąd, jak i przez celowe nadużycie uprawnień; wymagają nadzoru organizacyjnego i kontroli dostępu.

6. **Zorganizowane grupy przestępcze** – działają głównie dla zysku finansowego, elastycznie przenosząc aktywność tam, gdzie pojawiają się nowe możliwości i podatności.

7. **Terroryści** – podmioty kierujące się ideologią, wykorzystujące cyberataki do realizacji swoich celów.

8. **Szpiedzy przemysłowi** – dążą do przejęcia cennego *know-how*, technologii, projektów czy informacji handlowych (podkreślano, że informacja i *know-how* mają ogromną wartość w konkurencji gospodarczej, a relacje osobiste czy dostęp do obiektów/urządzeń mogą stanowić wektor ryzyka).

9. **Służby wywiadowcze** – wykorzystują wyspecjalizowane metody i narzędzia do pozyskiwania informacji o przeciwniku, konkurencji czy otoczeniu międzynarodowym.

### Najczęstsze metody przeprowadzania cyberataków (wg wykładu)

* **Ataki z zewnątrz przez sieci zewnętrzne (Internet) oraz połączenia/repozytoria/oprogramowanie** – wynik połączenia z globalną siecią i otwarcia usług/interfejsów na świat.

* **Wykorzystanie nieprawidłowo skonfigurowanych lub nieaktualizowanych (niepaczowanych) elementów sieciowych**, w tym urządzeń **Internetu rzeczy (IoT)** – rozproszone urządzenia o słabej konfiguracji lub bez aktualizacji stanowią łatwy cel ataków.

* **Wyłudzanie loginów, haseł i danych uwierzytelniających** – zarówno w świecie cyfrowym (przejęcia poświadczeń), jak i fizycznym/analogowym (np. nakładki na bankomaty / *skimming* odczytujące kartę i PIN oraz kopiowanie kart).

* **Ataki fizyczne** – bezpośrednie działania materialne na urządzenia, nośniki lub infrastrukturę (uszkodzenie, zniszczenie, kradzież nośnika, nieuprawnione przejęcie dostępu), co uzasadnia stosowanie zabezpieczeń fizycznych, kopii zapasowych oraz ośrodków rezerwowych.

* **Ruch boczny / poprzeczny w sieci (*lateral movement*)** – po uzyskaniu przyczółka w sieci atakujący przemieszcza się między kolejnymi systemami, kontami i zasobami, aby dotrzeć do wrażliwych danych lub kluczowej infrastruktury.

* **Ataki z wykorzystaniem inżynierii społecznej i mediów społecznościowych** – zbieranie informacji publikowanych przez ludzi (również z użyciem analizy danych/AI) w celu budowania wiedzy o celach i skuteczniejszego planowania ataków.

## Kryptografia, komputery kwantowe i poufność (dyskusja z wykładu)

Na wykładzie omówiono panel dyskusyjny (z udziałem przedstawicieli m.in. firm technologicznych typu IBM oraz środowisk wojskowych) dotyczący wpływu rozwoju komputerów kwantowych na poufność:

* **Komputery kwantowe a poufność:** Wskazywano, że rozwój komputerów kwantowych – w tym dostępność ich mocy obliczeniowej w modelu komercyjnym („wykupienie usługi za pieniądze”) – może zagrozić poufności w dotychczasowym rozumieniu (w obszarach takich jak bankowość, szyfrowanie plików czy autoryzacja).

* **Jawne algorytmy w administracji publicznej:** W administracji i otwartych standardach stosuje się algorytmy jawne (opublikowane). Poufność opiera się na tajności klucza, a nie na ukryciu samego algorytmu. Gdy pojawiają się skuteczne ataki, ogłaszany jest konkurs / proces wyłonienia nowego algorytmu, który następnie jest publikowany i wdrażany.

* **Argument o algorytmach niejawnych:** Przedstawiciele środowisk wojskowych zwracali uwagę, że stosowanie niejawnych algorytmów obok niejawnych kluczy i haseł tworzy „podwójną trudność” dla atakującego. W dyskusji podkreślano jednak, że wobec gwałtownego wzrostu mocy obliczeniowej oraz rozwoju technik analizy/uczenia sam brak jawności algorytmu nie daje trwałej gwarancji bezpieczeństwa.

* **Znaczenie źródła losowości:** Do generowania bezpiecznych kluczy i haseł konieczne są wiarygodne, nieprzewidywalne źródła losowości. Zwykły zegar systemowy jest powtarzalny/przewidywalny, dlatego należy stosować źródła losowości trudne do przewidzenia.

*(Szczegółowe omówienie kryptografii – w tym funkcji skrótu, szyfrowania symetrycznego i asymetrycznego, podpisów cyfrowych oraz ataków kryptograficznych – zapowiedziano na kolejne zajęcia).*

## Regulacje unijne: dyrektywy NIS i NIS2

### Ewolucja: dyrektywa NIS i dyrektywa NIS2

* **Dyrektywa NIS** (dyrektywa (UE) 2016/1148) wprowadziła pierwsze ogólnoeuropejskie ramy bezpieczeństwa sieci i systemów informatycznych: zobowiązania państw członkowskich, powołanie odpowiednich instytucji oraz współpracę państw w Europie.

* **Dyrektywa NIS2** (dyrektywa Parlamentu Europejskiego i Rady (UE) 2022/2555) stanowi **rozszerzenie i unowocześnienie** dyrektywy NIS – poszerza zakres podmiotowy i sektorowy, doprecyzowuje wymagania w zakresie zarządzania ryzykiem, ujednolica harmonogram zgłaszania incydentów oraz zaostrza nadzór i egzekwowanie przepisów.

### Co określa dyrektywa NIS2 (wg slajdów i przepisów UE)

1. **Obowiązki państw członkowskich:** przyjęcie krajowych strategii cyberbezpieczeństwa oraz wyznaczenie lub powołanie właściwych organów, organów ds. zarządzania kryzysowego w cyberbezpieczeństwie, pojedynczych punktów kontaktowych ds. cyberbezpieczeństwa oraz zespołów reagowania na incydenty bezpieczeństwa komputerowego (**CSIRT** – *Computer Security Incident Response Team*).

2. **Środki zarządzania ryzykiem i obowiązki zgłaszania incydentów:** środki zarządzania ryzykiem w cyberbezpieczeństwie (m.in. analiza ryzyka, ciągłość działania, bezpieczeństwo łańcucha dostaw, kryptografia, MFA, higiena cybernetyczna i szkolenia) oraz obowiązki zgłaszania poważnych incydentów spoczywające na podmiotach objętych dyrektywą.

3. **Wymiana informacji:** zasady i obowiązki w zakresie wymiany informacji o cyberbezpieczeństwie.

4. **Nadzór i egzekwowanie przepisów:** obowiązki państw członkowskich w zakresie kontroli, nadzoru i egzekwowania przepisów.

**Harmonogram zgłaszania incydentów w NIS2 (art. 23):**

* **Wczesne ostrzeżenie:** w ciągu **24 godzin** od powzięcia wiedzy o poważnym incydencie,

* **Zgłoszenie incydentu:** w ciągu **72 godzin** (z wstępną oceną wagi, skutków oraz wskaźników kompromitacji, o ile są dostępne),

* **Raport końcowy:** nie później niż **1 miesiąc** po zgłoszeniu incydentu (z pełnym opisem, przyczyną źródłową i zastosowanymi działaniami).

### Sektory wysokiej krytyczności – Załącznik I (11 sektorów ze slajdu)

 1. **Energetyka**

    * a) energia elektryczna,

    * b) system ciepłowniczy lub chłodniczy,

    * c) ropa naftowa,

    * d) gaz,

    * e) wodór.

 2. **Transport**

    * a) transport lotniczy,

    * b) transport kolejowy,

    * c) transport wodny,

    * d) transport drogowy.

 3. **Bankowość**

 4. **Infrastruktura rynków finansowych**

 5. **Opieka zdrowotna**

 6. **Woda pitna**

 7. **Ścieki**

 8. **Infrastruktura cyfrowa**

 9. **Zarządzanie usługami ICT (między przedsiębiorstwami / B2B)**

10. **Podmioty administracji publicznej**

11. **Przestrzeń kosmiczna**

*(W dyrektywie NIS2 funkcjonuje również **Załącznik II** obejmujący inne sektory krytyczne, m.in. pocztę i kurierów, odpady, chemikalia, żywność, produkcję, dostawców usług cyfrowych oraz badania naukowe).*

### Podmioty kluczowe a ważne oraz zasada samoidentyfikacji

* **Podmioty kluczowe** (m.in. duże podmioty z sektorów Załącznika I) – podlegają **nadzorowi proaktywnemu (*ex ante*)** oraz wyższym maksymalnym sankcjom finansowym (w dyrektywie NIS2 co najmniej 10 mln EUR lub 2% całkowitego rocznego światowego obrotu).

* **Podmioty ważne** (m.in. średnie podmioty z Załącznika I oraz średnie i duże podmioty z Załącznika II) – podlegają **nadzorowi reaktywnemu (*ex post*)**, podejmowanemu po incydencie lub naruszeniu (maksymalne kary w dyrektywie NIS2 co najmniej 7 mln EUR lub 1,4% światowego obrotu).

* **Samoidentyfikacja:** kryteria sektorowo-wielkościowe zastępują dawne wyznaczanie operatorów usług kluczowych wyłącznie indywidualną decyzją.

### Jurysdykcja, rejestracja i wzajemna pomoc (wg slajdu 5)

* Podmioty objęte dyrektywą podlegają co do zasady państwu członkowskiemu UE, w którym mają **główne miejsce prowadzenia działalności** (z określonymi wyjątkami) – tj. państwu, w którym przeważnie podejmują decyzje dotyczące środków zarządzania ryzykiem w cyberbezpieczeństwie.

* Podmiot **spoza UE**, który nie ma miejsca prowadzenia działalności w Unii, ale oferuje usługi na jej terenie, **wyznacza przedstawiciela w UE**.

* Państwa członkowskie, do których skierowano wniosek o **wzajemną pomoc**, mogą – w granicach wniosku – stosować środki nadzoru i egzekwowania przepisów wobec podmiotu świadczącego usługi lub posiadającego sieć bądź system informatyczny na ich terytorium.

### Współpraca na poziomie unijnym i międzynarodowym (wg slajdu 6)

* **Grupa Współpracy (*Cooperation Group*)** – współpraca strategiczna państw członkowskich, Komisji Europejskiej i **ENISA**.

* **Sieć CSIRT (*CSIRTs Network*)** – współpraca operacyjno-techniczna między krajowymi zespołami reagowania na incydenty (wspierana m.in. logotypem *CSIRTs NETWORK*).

* **Europejska sieć organizacji łącznikowych do spraw kryzysów cyberbezpieczeństwa (EU-CyCLONe)** – sieć ds. zarządzania kryzysowego w cyberbezpieczeństwie przy incydentach na dużą skalę.

* **Współpraca międzynarodowa** – wspólne wymagania i standardy ułatwiają komunikację i współdziałanie państw.

## Polityka cyberbezpieczeństwa Polski

### Ustawa o KSC i Nowa Strategia Cyberbezpieczeństwa RP do 2029 r.

* Dyrektywy unijne wyznaczają wymagania dla państw członkowskich. W Polsce fundamentem prawnym i organizacyjnym jest **ustawa o Krajowym Systemie Cyberbezpieczeństwa (KSC)** oraz dokumenty strategiczne.

* **Nowa Strategia Cyberbezpieczeństwa Rzeczypospolitej Polskiej do 2029 r.** została przyjęta przez Radę Ministrów **10 marca 2026 r.** jako **uchwała nr 92 Rady Ministrów** i ogłoszona w *Monitorze Polskim* (2026 r., poz. 309; ogłoszenie 23 marca 2026 r.). Dokument określa ryzyka, szanse i wyzwania dla cyberbezpieczeństwa w Polsce, wyznacza kierunki rozwoju bezpieczeństwa cyfrowego kraju do 2029 r. oraz wzmacnia **KSC** (przepisy, instytucje i procedury).

* W krajowym systemie działają trzy zespoły **CSIRT poziomu krajowego**: **CSIRT NASK** (sektor cywilny; koordynator CVD), **CSIRT GOV** (administracja rządowa i infrastruktura krytyczna) oraz **CSIRT MON** (sektor obronny).

### Pięć głównych celów / obszarów strategii (wg slajdów i wykładu)

| Obszar / cel | Zakres działań i treść (wg slajdów i wykładu) | 
| ----- | ----- | 
| **Ad. 1 Odporność państwa** | Wielopoziomowy plan działań wzmacniający odporność kraju na zagrożenia i ataki w cyberprzestrzeni; ochrona obywateli, przedsiębiorstw i instytucji publicznych. Dla specjalistów ICT oznacza przejrzyste standardy, określone wymagania oraz pracę opartą na mierzalnych i jasnych procesach. Państwo ma mieć plany i procedury, realizować je oraz na bieżąco dostosowywać do nowych zagrożeń. | 
| **Ad. 2 Szybka reakcja** | Zespoły i mechanizmy szybkiego reagowania na incydenty i zdarzenia. Na wykładzie wskazano m.in. zespoły działające dla sektora finansowego oraz dla ochrony zdrowia (oraz rozwój kolejnych struktur reagowania). | 
| **Ad. 3 Bezpieczeństwo dostaw** | Bezpieczeństwo łańcucha dostaw ICT. Wzmocnienie kontroli nad dostawcami technologii, usług chmurowych i oprogramowania, w tym wprowadzenie wymogów cyberbezpieczeństwa w zamówieniach publicznych oraz audyty/weryfikacja dostawców (nadzór właściwego ministra). | 
| **Ad. 4 Edukacja** | Systemowe budowanie kompetencji cybernetycznych w administracji, sektorze prywatnym i edukacji (szkolenia, certyfikacje, programy partnerskie). Rosnące zapotrzebowanie na specjalistów: architektów bezpieczeństwa, inżynierów zgodności regulacyjnej, specjalistów *SOC (Security Operations Center)*, zespoły *CSIRT*, ekspertów wywiadu o zagrożeniach (*CTI*) oraz specjalistów bezpieczeństwa *OT*. Kluczowym celem jest uwrażliwianie ludzi, aby ograniczali błędy. | 
| **Ad. 5 Powiązanie z prawem UE** | Ścisła synchronizacja z dyrektywą *NIS2 (Network and Information Security 2)* oraz nowelizacją ustawy o KSC, która redefiniuje m.in. pojęcia „podmiotu kluczowego” i „podmiotu ważnego”. Wspólne wymagania ułatwiają komunikację i współpracę między państwami. | 

### Dodatkowe zagadnienia strategii oraz pojęcia pokrewne

* **Bezpieczeństwo łańcucha dostaw produktów i usług ICT** wykorzystywanych przez podmioty świadczące usługi (*supply chain security* – ryzyko ataku przez zewnętrznego dostawcę, np. zainfekowaną aktualizację lub kompromitację podwykonawcy).

* **Zarządzanie podatnościami i skoordynowane ujawnianie podatności (CVD)** zgodnie z dyrektywą NIS2.

* **Rozwój i integracja zaawansowanych technologii** wspierających nowoczesne środki zarządzania ryzykiem.

* **Kształcenie, szkolenia, świadomość, B+R oraz dobre praktyki, kontrola i higiena cyfrowa**.

* **Procedury i narzędzia wymiany informacji**.

* **OT vs. IT** – w systemach przemysłowych/operacyjnych (*Operational Technology*, np. ICS/SCADA) priorytetem jest dostępność, niezawodność i bezpieczeństwo fizyczne/procesowe; wdrożenia poprawek czy zmian muszą uwzględniać ciągłość pracy urządzeń.

## Środki zapobiegawcze i fazy realizacji inicjatywy cyberbezpieczeństwa

### Siedem środków zapobiegawczych cyberataków (wg slajdów i wykładu)

1. **Segregacja zasobów i segmentacja sieci:**

   * Stosowanie dodatkowych środków ostrożności poza wbudowanymi funkcjami systemów.

   * Przeglądy luk w sieci z udziałem wykwalifikowanych osób i odpowiednich narzędzi w celu wykrycia pomijanych punktów dostępu.

   * Unikanie umieszczania kluczowych zasobów we wspólnej domenie bez odpowiedniej izolacji.

   * Stosowanie stref zdemilitaryzowanych (**DMZ**) oraz rozwiązań kontroli eksportu danych (np. diod danych / *data diodes* tam, gdzie jest to wymagane) i weryfikacja połączeń zewnętrznych dostawców.

2. **Zarządzanie dostępem użytkowników:**

   * Ograniczanie nieuprawnionego dostępu oraz wykrywanie i blokowanie powiązanej aktywności.

   * Prowadzenie i regularne aktualizowanie polityk bezpieczeństwa według ustalonego harmonogramu.

   * Stosowanie **uwierzytelniania wieloskładnikowego (MFA)** w całej organizacji (np. z dodatkowym składnikiem jak PIN, kod/SMS, token).

   * Białe listy, rejestrowanie zatwierdzonych adresów i lokalizacji, alarmy portowe wspierające identyfikację systemów kontroli dostępu.

   * Zmiana fabrycznych haseł/kodów dostępu, wymuszanie odpowiedniej długości i regularna wymiana haseł oraz odbieranie uprawnień osobom odchodzącym.

3. **Częste patchowanie sprzętu informatycznego i nadzór nad oprogramowaniem:**

   * Regularne instalowanie aktualizacji oprogramowania układowego (*firmware*) oraz poprawek oprogramowania/aplikacji.

   * Rutynowe, nieinwazyjne aktualizacje kluczowych komponentów warto wdrażać na bieżąco, a w ostateczności łączyć z corocznym serwisem/konserwacją systemów.

   * Stały nadzór nad wersjami zainstalowanego oprogramowania (w tym z wykorzystaniem narzędzi monitorujących konfigurację/zasoby) oraz ograniczanie nieautoryzowanego instalowania programów czy używania nośników (np. pamięci USB), o ile jest to uzasadnione specyfiką instytucji.

4. **Dokonywanie weryfikacji i walidacji oprogramowania, logiki i kodów wykonywalnych:**

   * Testy weryfikacyjne i walidacyjne potwierdzające, że zmiany w logice, kodzie i skryptach wprowadziła uprawniona osoba.

   * Wykorzystywanie środowisk testowych/emulowanych do nadzoru nad niepożądanymi zmianami logiki i parametrów sprzętu oraz do szkolenia operatorów bez ryzyka dla środowiska produkcyjnego.

   * Stosowanie narzędzi automatycznego wykrywania zmian w logice, prowadzenie modyfikacji w kontrolowanym środowisku oraz utrzymywanie aktualnych kopii zapasowych.

5. **Dodanie zabezpieczeń fizycznych:**

   * Stosowanie fizycznych blokad, wydzielonych stref dostępu, kontroli wejść, zamknięć/plomb i nadzoru (np. dla serwerowni, szaf, archiwów i nośników), aby uniemożliwić dostęp do infrastruktury bez pokonania warstwy fizycznej.

6. **Przeprowadzanie szkoleń pracowników z zakresu cyberbezpieczeństwa:**

   * Ograniczanie błędów personelu (w tym w środowiskach produkcyjnych/przemysłowych) poprzez regularne szkolenia i budowanie świadomości odpowiedzialności.

   * Szkolenia powinny obejmować wykrywanie cyberataków, ochronę danych osobowych, uwierzytelnianie oraz sposoby obrony.

   * Należy kierować je do wszystkich grup: zarządu i kierownictwa, zespołów operacyjnych (OT), administratorów oraz użytkowników. Szkolenia mają znaczenie zarówno praktyczne, jak i formalne/organizacyjne (dokumentowanie realizacji i budowanie należytej staranności/rozliczalności).

7. **Opracowanie planu reagowania na cyberincydenty i ciągłości działania:**

   * Przygotowanie praktycznego planu działania na wypadek incydentu lub wykrycia zagrożenia, regularne jego ćwiczenie (np. podczas warsztatów), udostępnienie osobom reagującym oraz aktualizacja po incydentach (wnioski *post-mortem* / analiza zdarzeń przeszłych).

   * Łączenie aspektów technicznych, organizacyjnych i prawnych. Plan powinien zawierać m.in.:

     * wykaz zdarzeń/sytuacji uruchamiających procedurę reagowania lub naprawczą,

     * zasady pracy systemu komputerowego (w tym przemysłowego) w trybie ręcznym,

     * podział ról i obowiązków osób zarządzających oraz administrujących systemem,

     * wykaz połączeń sieciowych lub elektronicznych odłączanych od otoczenia zewnętrznego,

     * zestawienie blokad i zabezpieczeń odpornych na ataki cybernetyczne, ograniczających straty i wtórne awarie,

     * procedury tworzenia kopii zapasowych systemu oraz bezpiecznego przechowywania danych (w tym w ośrodkach zapasowych/odpornych szafach i lokalizacjach),

     * kompletne, aktualne schematy logiczne sieci komputerowych oraz dane o konfiguracji komponentów (wspierane automatyzacją zbierania danych sieciowych),

     * wykaz osób uprawnionych do dostępu fizycznego,

     * wykaz osób uprawnionych do dostępu w cyberprzestrzeni,

     * kontaktową listę personelu na sytuacje awaryjne (m.in. dostawców sprzętu i oprogramowania, administratorów sieci, obsługi technicznej/pomocniczej).

### Cztery fazy realizacji inicjatywy cyberbezpieczeństwa (wg slajdów i wykładu)

Warto wyznaczać **osoby odpowiedzialne (*owners* – „właścicieli”)** za cyberbezpieczeństwo poszczególnych zasobów informatycznych oraz korzystać ze wsparcia specjalistów/konsultantów tam, gdzie przyspiesza to wdrożenie i podnosi jakość – pamiętając o precyzyjnym określaniu zakresu odpowiedzialności i zapisów umownych.

1. **Faza 1. Projekt i platforma cyberbezpieczeństwa:** najbardziej złożona i czasochłonna faza (często z udziałem firm konsultingowych). Obejmuje projektowanie infrastruktury, polityk i procedur, identyfikację systemów i personelu, określenie ról, dostępu i praw w systemach informatycznych oraz budowanie polityk na ich podstawie. Wymaga dużego zaangażowania interesariuszy.

2. **Faza 2. Odnalezienie i analiza luk w systemach:** obejmuje analizę projektu cyberbezpieczeństwa oraz identyfikację potencjalnych słabych punktów i ryzyk wraz z oceną ich wpływu na instytucję. Wykryte luki należy uwzględniać i cyklicznie aktualizować. Analizy prowadzi doświadczony personel z użyciem narzędzi klasy *Sniffer (Packet Sniffer)* przechwytujących pakiety w sieci w celu wykrywania anomalii przepływu i luk w zabezpieczeniach.

3. **Faza 3. Opracowanie i wdrożenie polityk, procedur i praktyk cyberbezpieczeństwa:** właściwe wdrożenie polityk, procedur i praktyk (z wykorzystaniem list kontrolnych oraz wsparcia specjalistów). Kluczową metodą na tym etapie jest **utwardzanie systemu (*system hardening*)** (wyłączanie zbędnych usług/portów, ograniczanie powierzchni ataku, wzmacnianie konfiguracji).

4. **Faza 4. Przeprowadzanie audytów cyberbezpieczeństwa:** obejmuje m.in. kompleksowe testy penetracyjne potwierdzające skuteczność wdrożonych środków. Zwykle realizują je wyspecjalizowane firmy zewnętrzne (etap wymagający największego zaangażowania zewnętrznych ekspertów przy wdrażaniu nowego planu). Przeszkolenie wewnętrznego zespołu we wszystkich fazach pozwala z czasem wykorzystywać tę wiedzę również przy audytach w innych organizacjach.

## Słownik kluczowych pojęć i skrótów

| Skrót / pojęcie | Znaczenie | 
| ----- | ----- | 
| **CIA** | *Confidentiality, Integrity, Availability* – poufność, integralność, dostępność (dyspozycyjność) | 
| **NIS / NIS2** | Dyrektywy Unii Europejskiej dotyczące bezpieczeństwa sieci i systemów informacyjnych (NIS: 2016/1148; NIS2: 2022/2555) | 
| **KSC** | Krajowy System Cyberbezpieczeństwa | 
| **CSIRT** | *Computer Security Incident Response Team* – zespół reagowania na incydenty bezpieczeństwa komputerowego (w Polsce na poziomie krajowym: CSIRT NASK, CSIRT GOV, CSIRT MON) | 
| **ENISA** | *European Union Agency for Cybersecurity* – Agencja Unii Europejskiej ds. Cyberbezpieczeństwa | 
| **EU-CyCLONe** | *European Cyber Crises Liaison Organisation Network* – europejska sieć organizacji łącznikowych ds. kryzysów cyberbezpieczeństwa | 
| **CVD** | *Coordinated Vulnerability Disclosure* – skoordynowane ujawnianie podatności | 
| **SOC** | *Security Operations Center* – centrum operacji bezpieczeństwa | 
| **CTI** | *Cyber Threat Intelligence* – wywiad o zagrożeniach cybernetycznych | 
| **OT** | *Operational Technology* – technologie operacyjne (np. systemy sterowania przemysłowego) | 
| **ICT** | *Information and Communication Technology* – technologie informacyjno-komunikacyjne | 
| **PKI / CA** | *Public Key Infrastructure* / *Certificate Authority* – infrastruktura klucza publicznego / urząd certyfikacji | 
| **DDoS / DoS** | *Distributed Denial of Service* / *Denial of Service* – rozproszona odmowa usługi / odmowa usługi | 
| **APT** | *Advanced Persistent Threat* – zaawansowane trwałe zagrożenie | 
| **MFA** | *Multi-Factor Authentication* – uwierzytelnianie wieloskładnikowe | 
| **DMZ** | *Demilitarized Zone* – strefa zdemilitaryzowana | 
| **FDE** | *Full Disk Encryption* – pełne szyfrowanie dysku | 
| **OSINT** | *Open-Source Intelligence* – wywiad oparty na jawnych źródłach | 
| **IoT** | *Internet of Things* – Internet rzeczy | 

## Pytania kontrolne i pełne odpowiedzi

### Zdefiniuj cyberbezpieczeństwo w ujęciu wykładowym i wymień elementy triady CIA.

**Odpowiedź:**
W ujęciu wykładowym **cyberbezpieczeństwo** to **akceptowalny stopień bezpieczeństwa w sferze cyber** (cyberprzestrzeni). Przyjmuje się, że nie ma systemów całkowicie (w 100%) bezpiecznych, lecz istnieją systemy bezpieczne na poziomie akceptowalnym; jeśli poziom jest nieakceptowalny, trzeba wdrażać działania i liczyć się z kosztami.
Elementy **triady CIA** to:

1. **Poufność (*Confidentiality*)** – ochrona informacji przed dostępem i odczytem przez osoby/podmioty nieuprawnione.

2. **Integralność (*Integrity*)** – zapewnienie kompletności, rzetelności i nienaruszalności danych oraz ochrona przed ich nieuprawnioną modyfikacją, zniekształceniem lub zniszczeniem.

3. **Dostępność / dyspozycyjność (*Availability*)** – zapewnienie uprawnionym podmiotom ciągłego i terminowego dostępu do informacji oraz zasobów w wymaganym czasie.

### Czym różni się atak na bezpieczeństwo, mechanizm zabezpieczający, usługa ochrony i polityka bezpieczeństwa? Podaj przykłady mechanizmów zapobiegawczych, wykrywających i korygujących.

**Odpowiedź:**

* **Atak na bezpieczeństwo** to jakiekolwiek działanie naruszające bezpieczeństwo informacji należących do firmy lub instytucji.

* **Mechanizm zabezpieczający** to rozwiązanie (narzędzie, funkcja, środek) przeznaczone do wykrywania, zapobiegania i likwidowania skutków ataku.

* **Usługa ochrony** to działanie zwiększające bezpieczeństwo systemów informatycznych z użyciem mechanizmów zabezpieczających, określające jakie właściwości ochronne zapewnia system.

* **Polityka bezpieczeństwa** to całościowy model/opis wdrażania i użytkowania systemu bezpieczeństwa w firmie lub instytucji („sposób działania, który ma poprawić bezpieczeństwo”), wyznaczający zasady, cele, role i procedury.

Przykłady mechanizmów ze względu na funkcję:

* **Zapobiegawcze:** zapora sieciowa (*firewall*), system zapobiegania włamaniom (*IPS*), kontrola dostępu, segmentacja sieci, *MFA*, *system hardening*.

* **Wykrywające:** systemy wykrywania włamań (*IDS*), *SIEM*, analiza logów, skanowanie podatności, narzędzia do analizy ruchu sieciowego (*packet sniffer*).

* **Korygujące:** odtwarzanie danych z kopii zapasowych, izolacja zagrożonego zasobu/hosta, przełączenie na ośrodek rezerwowy.

### Wymień 7 usług ochrony i podaj po jednym mechanizmie dla każdej z nich.

**Odpowiedź:**

1. **Poufność danych (*Confidentiality*)** – szyfrowanie (np. AES lub TLS/IPsec ESP).

2. **Kontrola dostępu (*Access control*)** – mechanizm kontroli uprawnień (np. RBAC / ACL lub wydzielone strefy dostępu fizycznego).

3. **Uwierzytelnianie (*Authentication*)** – uwierzytelnianie wieloskładnikowe (*MFA*, np. hasło + kod/token).

4. **Integralność (*Integrity*)** – funkcja skrótu (*hash*, np. SHA-2/SHA-3) lub kod bezpieczeństwa/HMAC.

5. **Niezaprzeczalność (*Non-repudiation*)** – podpis cyfrowy (z wykorzystaniem PKI).

6. **Dystrybucja kluczy (*Key management*)** – protokół wymiany/uzgadniania kluczy (np. Diffie-Hellman / IKEv2) lub infrastruktura urzędu certyfikacji (CA).

7. **Dyspozycyjność (*Availability*)** – redundancja / klaster wysokiej dostępności (HA) lub kopie zapasowe i ośrodki rezerwowe.

### Czym różni się poufność od integralności? Jak działa weryfikacja pliku za pomocą funkcji skrótu (*hash*)?

**Odpowiedź:**

* **Poufność** polega na tym, że nie pozwalamy osobom nieuprawnionym **przeczytać** wiadomości (chronimy treść przed ujawnieniem).

* **Integralność** polega na tym, że nie pozwalamy na **zmianę treści** – nawet jeśli ktoś może treść przeczytać, nie może jej niepostrzeżenie zmodyfikować.

* **Weryfikacja pliku przez *hash*:** funkcja skrótu wyznacza z pliku krótki, stałej długości ciąg znaków (skrót / „pieczątka”). Każda modyfikacja lub uszkodzenie pliku powoduje zmianę wartości skrótu. Pobierając plik, użytkownik oblicza jego skrót lokalnie i porównuje z podanym skrótem referencyjnym – zgodność oznacza, że plik jest nienaruszony.

### Jak dzielimy zagrożenia (aktywne, pasywne wewnętrzne, pasywne zewnętrzne)? Podaj przykłady ryzyk pasywnych i aktywnych dla farmy serwerów, infrastruktury teleinformatycznej i nośników danych.

**Odpowiedź:**
Ogólny podział zagrożeń:

* **Zamierzone (aktywne)** – działania z premedytacją, świadomie wykraczające poza obowiązki lub wyrządzające szkodę (np. haker, szpieg, wandalizm, terroryzm, sabotaż).

* **Losowe (pasywne) wewnętrzne** – niezamierzone błędy ludzi, zaniedbania użytkowników, defekty sprzętu/oprogramowania, zniekształcenie lub utrata informacji.

* **Losowe (pasywne) zewnętrzne** – czynniki zewnętrzne/środowiskowe: temperatura, wilgotność, zanieczyszczenie powietrza, zakłócenia zasilania, wyładowania atmosferyczne, klęski żywiołowe.

Przykłady według klas infrastruktury:

* **Farma serwerów, centrum informatyczne:**

  * *Ryzyko pasywne:* kataklizmy (pożar, powódź), awaria infrastruktury technicznej.

  * *Ryzyko aktywne:* podpalenie, sabotaż, odcięcie zasilania.

* **Infrastruktura teleinformatyczna:**

  * *Ryzyko pasywne:* błędy przesyłania lub adresowania, zniszczenie elementów sieci teleinformatycznych.

  * *Ryzyko aktywne:* podsłuch linii, modyfikacja przesyłanych danych, celowe uszkodzenie.

* **Nośniki danych:**

  * *Ryzyko pasywne:* uszkodzenie nośnika danych, zniszczenie danych elektrycznością statyczną lub polem magnetycznym, uszkodzenie z powodu starości.

  * *Ryzyko aktywne:* kradzież nośników, podmiana nośnika, kopiowanie nośnika w celu analizy danych.

### Jakie skutki biznesowe mogą wywołać zagrożenia?

**Odpowiedź:**
Zagrożenia i incydenty mogą wywołać:

* bezpośrednie straty finansowe (np. utrata przewagi/dominującej technologii, *know-how*, koszty odtwarzania),

* pośrednie straty finansowe (np. koszty sądowe, sankcje prawne),

* utratę prestiżu, wiarygodności, klientów i kontrahentów (oraz konieczność odbudowy marki),

* przerwę w pracy, utratę sprzętu, dezorganizację lub załamanie działalności,

* konieczność wymiany oferowanych produktów,

* konieczność zmiany konfiguracji systemu komputerowego,

* wzrost składek ubezpieczeniowych,

* ucieczkę kadry.

### Co określa NIS2, jakie sektory obejmuje Załącznik I oraz na czym polega podział na podmioty kluczowe i ważne (wraz z samoidentyfikacją)?

**Odpowiedź:**
Dyrektywa **NIS2** ((UE) 2022/2555) rozwija i unowocześnia dyrektywę NIS oraz określa: (1) obowiązki państw członkowskich (krajowe strategie, właściwe organy, organy zarządzania kryzysowego, pojedyncze punkty kontaktowe, zespoły CSIRT), (2) środki zarządzania ryzykiem i obowiązki zgłaszania incydentów dla objętych podmiotów (w tym terminy zgłoszeń: wczesne ostrzeżenie w 24 h, zgłoszenie w 72 h, raport końcowy w 1 miesiąc), (3) zasady wymiany informacji oraz (4) nadzór i egzekwowanie przepisów.

**Sektory wysokiej krytyczności (Załącznik I – 11 sektorów):**

 1. Energetyka (energia elektryczna, system ciepłowniczy lub chłodniczy, ropa naftowa, gaz, wodór),

 2. Transport (lotniczy, kolejowy, wodny, drogowy),

 3. Bankowość,

 4. Infrastruktura rynków finansowych,

 5. Opieka zdrowotna,

 6. Woda pitna,

 7. Ścieki,

 8. Infrastruktura cyfrowa,

 9. Zarządzanie usługami ICT (między przedsiębiorstwami),

10. Podmioty administracji publicznej,

11. Przestrzeń kosmiczna.

**Podmioty kluczowe a ważne i samoidentyfikacja:**

* **Podmioty kluczowe** (m.in. duże podmioty z Załącznika I) podlegają nadzorowi proaktywnemu (*ex ante*) i wyższym maksymalnym karom finansowym.

* **Podmioty ważne** (m.in. średnie podmioty z Załącznika I oraz średnie i duże z Załącznika II) podlegają nadzorowi reaktywnemu (*ex post*).

* Zastosowano **zasadę samoidentyfikacji** opartą na kryteriach sektorowo-wielkościowych zamiast samego wyznaczania wyłącznie decyzją administracyjną.

### Jak działa jurysdykcja w NIS2, co z podmiotami spoza UE oraz jak działa wzajemna pomoc?

**Odpowiedź:**

* Podmiot podlega co do zasady jurysdykcji państwa członkowskiego UE, w którym ma **główne miejsce prowadzenia działalności** (z określonymi wyjątkami) – tj. tam, gdzie przeważnie zapadają decyzje dotyczące środków zarządzania ryzykiem w cyberbezpieczeństwie.

* Podmiot **spoza UE**, nieposiadający miejsca prowadzenia działalności w Unii, ale oferujący w niej usługi, **wyznacza przedstawiciela w UE**.

* Państwa członkowskie udzielają sobie **wzajemnej pomocy** – państwo, do którego skierowano wniosek, może w granicach tego wniosku stosować środki nadzoru i egzekwowania przepisów wobec podmiotu świadczącego usługi lub posiadającego sieć/system informatyczny na jego terytorium.

### Jakie są zadania Grupy Współpracy, sieci CSIRT oraz EU-CyCLONe?

**Odpowiedź:**

* **Grupa Współpracy (*Cooperation Group*)** zapewnia strategiczną współpracę państw członkowskich, Komisji Europejskiej i ENISA.

* **Sieć CSIRT** zapewnia współpracę operacyjno-techniczną pomiędzy krajowymi zespołami reagowania na incydenty bezpieczeństwa komputerowego.

* **EU-CyCLONe** (europejska sieć organizacji łącznikowych ds. kryzysów cyberbezpieczeństwa) wspiera zarządzanie kryzysowe w cyberbezpieczeństwie podczas incydentów na dużą skalę.

### Wymień pięć głównych obszarów/celów Nowej Strategii Cyberbezpieczeństwa RP do 2029 r. oraz wskaż rolę krajowych zespołów CSIRT.

**Odpowiedź:**
*Nowa Strategia Cyberbezpieczeństwa RP do 2029 r.* (przyjęta uchwałą nr 92 Rady Ministrów 10 marca 2026 r., M.P. 2026 poz. 309, ogłoszona 23 marca 2026 r.) wyróżnia pięć głównych obszarów/celów:

1. **Ad. 1 Odporność państwa** – wielopoziomowy plan działań wzmacniający odporność państwa, ochrona obywateli, firm i instytucji oraz przejrzyste standardy i procesy dla ICT.

2. **Ad. 2 Szybka reakcja** – zespoły i zdolności szybkiego reagowania na incydenty (w tym m.in. zespoły dla sektora finansowego i ochrony zdrowia).

3. **Ad. 3 Bezpieczeństwo dostaw** – bezpieczeństwo łańcucha dostaw ICT, nadzór nad dostawcami technologii, chmury i oprogramowania oraz wymogi cyberbezpieczeństwa w zamówieniach publicznych.

4. **Ad. 4 Edukacja** – budowanie kompetencji w administracji, biznesie i edukacji, kształcenie specjalistów (architektów bezpieczeństwa, compliance, SOC, CSIRT, CTI, OT) oraz uwrażliwianie ludzi na błędy.

5. **Ad. 5 Powiązanie z prawem UE** – synchronizacja z dyrektywą NIS2 i nowelizacją ustawy o KSC (m.in. kategorie „podmiot kluczowy” i „podmiot ważny”).

W KSC działają trzy zespoły CSIRT poziomu krajowego: **CSIRT NASK** (sektor cywilny; koordynator CVD), **CSIRT GOV** (administracja rządowa i infrastruktura krytyczna) oraz **CSIRT MON** (sektor obronny).

### Dlaczego administracja publiczna stosuje jawne algorytmy szyfrowania, na czym polega argument wojska o niejawnych algorytmach oraz dlaczego ważna jest jakość źródła losowości?

**Odpowiedź:**

* W administracji publicznej stosuje się **jawne algorytmy szyfrowania**, ponieważ bezpieczeństwo opiera się na tajności klucza, a nie na ukryciu algorytmu – jawność umożliwia publiczną weryfikację i ocenę odporności, a w razie pojawienia się skutecznych ataków wyłania się i publikuje nowe algorytmy.

* **Argument wojska** wskazuje na stosowanie niejawnych algorytmów obok niejawnych kluczy i haseł, co ma tworzyć dla przeciwnika „podwójną trudność”; w dyskusji zaznaczono jednak, że wobec rosnącej mocy obliczeniowej (w tym rozwoju komputerów kwantowych) poleganie na niejawności algorytmu nie zwalnia z oceny długofalowego ryzyka.

* **Źródło losowości** musi być wiarygodne i nieprzewidywalne, ponieważ powtarzalność/przewidywalność (np. zwykłego zegara systemowego) ułatwiłaby odtworzenie lub odgadnięcie generowanych kluczy/sekretów.

### Wyjaśnij sens ekonomiczny tez Adiego Shamira.

**Odpowiedź:**
Tezy Adiego Shamira (*„Nie ma systemów całkowicie bezpiecznych, są tylko różne stopnie zagrożenia”* oraz *„Aby zmniejszyć zagrożenie o połowę, trzeba podwoić koszty”*) oznaczają, że dążenie do coraz wyższego poziomu bezpieczeństwa wiąże się z gwałtownie rosnącymi nakładami (finansowymi, technicznymi i organizacyjnymi), podczas gdy całkowite wyeliminowanie ryzyka jest niemożliwe. Dlatego w praktyce należy dążyć do **akceptowalnego poziomu bezpieczeństwa** i racjonalnie równoważyć koszty zabezpieczeń względem wartości chronionych zasobów oraz skali zagrożeń.

## Uwagi do materiałów źródłowych i luki wymagające dopracowania

* **Rozmazany slajd 4** (dotyczący podziału podmiotów w KSC/NIS2 – podmioty kluczowe i ważne oraz przykłady sektorów) – na zdjęciu obraz jest nieczytelny; warto zweryfikować pełny katalog podmiotów bezpośrednio w aktualnym tekście ustawy o KSC i wytycznych dla sektorów.

* **Brak slajdu „Ad. 2 – Szybka reakcja”** w zbiorze zdjęć – opis przygotowano na podstawie transkrypcji wykładu oraz założeń strategii.

* **Luki i zniekształcenia w transkrypcji wykładu** (m.in. fragmenty o dostawcach z Chin, zmianach w zarządach, uwagach dotyczących zamówień/umów oraz kwestiach organizacyjnych) – fragmenty trudne do pewnego odczytania w zapisie mowy zostały uporządkowane lub pominięte bez dopisywania niepotwierdzonych domysłów.

* **Zagadnienia zapowiedziane na kolejne zajęcia** – pełny wykład z kryptografii (szyfrowanie symetryczne i asymetryczne, funkcje skrótu, podpisy cyfrowe, ataki kryptograficzne), modele bezpieczeństwa oraz zagadnienia praktyczne z laboratorium (zapory sieciowe, IPsec VPN, SSL VPN, IPS, filtrowanie treści).