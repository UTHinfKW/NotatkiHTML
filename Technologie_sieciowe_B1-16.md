---
title: "Technologie sieciowe B1-16"
subtitle: "Kompletny podręcznik wykładowo-egzaminacyjny"
date: 2026-12-12
lang: pl
---

# Technologie sieciowe B1-16

**Kompendium wykładowo-egzaminacyjne**  
Wersja uzupełniona o materiały do 11 grudnia 2026 r.

> **Zakres i pewność źródeł.** Podstawą zakresu jest karta przedmiotu B1-16 dla roku akademickiego 2024/2025, znajdująca się w katalogu projektu. Zestawienie punkt po punkcie znajduje się w pliku ZAKRES. Rozdzielam wymagania z karty, treści widoczne w notatkach i transkrypcjach oraz rozszerzenia sprawdzone w dokumentacji technicznej. Karta pochodzi z roku 2024/2025 i może nie odzwierciedlać późniejszych zmian programu.

> **Transkrypcje.** Pliki SRT i tekstowe zawierają błędy rozpoznawania mowy. Liczby, skróty i twierdzenia, które są niejednoznaczne, sprawdzono na obrazie lub w standardzie; nieczytelnych szczegółów nie dopowiadam jako faktów.

> **Format.** Dokumentacja `formatmarktextmarkdown.md` opisuje rozszerzenia aktywne w MarkText, w tym Mermaid, PlantUML, LaTeX, przypisy i GitHub Alerts. Podręcznik wykorzystuje diagramy Mermaid, diagram PlantUML i bloki alertów zgodne z tą dokumentacją.

## Spis treści

- [Wprowadzenie do przedmiotu i architektury sieci komputerowych](#sec-1)
  - [Zakres opracowania i hierarchia źródeł](#sec-1-1)
  - [Geneza internetu, ARPANET i dokumenty RFC](#sec-1-2)
  - [Organizacje zarządzające zasobami internetu](#sec-1-3)
    - [Hierarchia przydziału zasobów internetowych](#sec-1-3-1)
  - [Klasyfikacja sieci ze względu na zasięg geograficzny](#sec-1-4)
- [Warstwa fizyczna, topologie i media transmisyjne](#sec-2)
  - [Topologia fizyczna a topologia logiczna](#sec-2-1)
  - [Media transmisyjne i złącza kablowe](#sec-2-2)
  - [Jednostki przepustowości i obliczenia czasu transmisji](#sec-2-3)
- [Modele referencyjne ISO/OSI i TCP/IP oraz klasyfikacja urządzeń](#sec-3)
  - [Model odniesienia ISO/OSI (7 warstw)](#sec-3-1)
  - [Model TCP/IP (DoD) a model ISO/OSI](#sec-3-2)
  - [Enkapsulacja i dekapsulacja danych](#sec-3-3)
  - [Klasyfikacja urządzeń sieciowych według warstw \[Wykład\]](#sec-3-4)
- [Warstwa łącza danych: Ethernet, adresacja MAC i protokół ARP](#sec-4)
  - [Budowa ramki Ethernet II oraz ramki tagowanej IEEE 802.1Q](#sec-4-1)
  - [MTU i ramki Jumbo (Jumbo Frames)](#sec-4-2)
  - [Adres fizyczny MAC (Media Access Control)](#sec-4-3)
  - [Protokół ARP (Address Resolution Protocol) oraz NDP](#sec-4-4)
- [Przełączanie (Switching), sieci VLAN i kontrola pętli (STP)](#sec-5)
  - [Zasada działania przełącznika (Switcha) i tablica adresów MAC](#sec-5-1)
  - [Domeny kolizyjne i domeny rozgłoszeniowe](#sec-5-2)
  - [Architektura łączenia przełączników w sieci L2 \[Wykład / Tablica\]](#sec-5-3)
  - [Sieci wirtualne VLAN (IEEE 802.1Q) \[Wykład / Tablica\]](#sec-5-4)
  - [Pętle w warstwie 2 i protokoły z rodziny STP (Spanning Tree Protocol)](#sec-5-5)
- [Warstwa sieciowa: adresowanie IPv4, podsieci (CIDR/VLSM) i IPv6](#sec-6)
  - [Budowa adresu IPv4 i klasy historyczne](#sec-6-1)
  - [Specjalne i zarezerwowane zakresy adresów IPv4](#sec-6-2)
  - [CIDR, formaty zapisu maski podsieci oraz obliczanie adresów](#sec-6-3)
  - [Podział na podsieci o zmiennej długości maski (VLSM)](#sec-6-4)
  - [Protokół IPv6 (Internet Protocol version 6)](#sec-6-5)
- [Protokoły pomocnicze warstwy sieciowej i autokonfiguracja: ICMP, IGMP, DHCP](#sec-7)
  - [Protokół ICMP (Internet Control Message Protocol)](#sec-7-1)
  - [Protokół IGMP (Internet Group Management Protocol)](#sec-7-2)
  - [Protokół DHCP (Dynamic Host Configuration Protocol) i SLAAC](#sec-7-3)
- [Routing statyczny, dynamiczny oraz komunikacja między VLAN-ami](#sec-8)
  - [Komunikacja między VLAN-ami (Inter-VLAN Routing) \[Wykład / Tablica\]](#sec-8-1)
  - [Topologia H1–H6, RT1–RT5 i przełącznik rdzeniowy](#sec-8-1-1)
  - [Połączony schemat routingu statycznego i NAT z tablicy](#sec-8-1-2)
  - [Tablica routingu: trasy Connected, statyczne i dynamiczne oraz AD](#sec-8-2)
  - [Protokoły routingu dynamicznego: OSPF, BGP i IS-IS](#sec-8-3)
    - [Materiał do samodzielnego przygotowania](#sec-8-3-7)
      - [BGP w praktyce operatorskiej: sesja, prefiksy i polityka](#sec-8-3-7-1)
      - [Schematy topologii BGP z tablicy: kolejne etapy](#sec-8-3-7-2)
  - [Technologie operatorskie: MPLS oraz VPLS](#sec-8-4)
- [Warstwa transportowa: protokoły TCP i UDP oraz fragmentacja IP](#sec-9)
  - [Porównanie protokołów TCP i UDP](#sec-9-1)
  - [Mechanizm działania TCP: 3-Way Handshake, flagi i potwierdzenia ACK](#sec-9-2)
  - [Zakresy portów i zestawienie portów znanych usług \[Wykład\]](#sec-9-3)
  - [Fragmentacja pakietów IP (IPv4 a IPv6)](#sec-9-4)
- [Warstwa aplikacji, system nazw domenowych (DNS) i protokół HTTP](#sec-10)
  - [System nazw domenowych DNS (Domain Name System)](#sec-10-1)
  - [Przebieg połączenia HTTP/HTTPS krok po kroku \[Wykład\]](#sec-10-2)
- [Bezpieczeństwo sieciowe, NAT, Firewalle oraz praktyka inżynierska (NOC)](#sec-11)
  - [Translacja adresów sieciowych NAT / PAT \[Tablica / notatki\]](#sec-11-1)
  - [Zapory sieciowe (Firewalle) i listy kontroli dostępu (ACL)](#sec-11-2)
  - [Bezpieczeństwo w warstwie 2: IEEE 802.1X oraz MACsec (802.1AE) \[Wykład\]](#sec-11-3)
  - [Praktyka eksploatacji sieci produkcyjnych: Okna serwisowe i NOC \[Wykład\]](#sec-11-4)
- [Diagnostyka warstwowa sieci (metodyka L1 → L7) \[Wykład\]](#sec-12)
  - [Metodyka diagnostyki od L1 do L7](#sec-12-1)
  - [Pytanie z wykładu: adresacja IP jest poprawna, ale ping nie działa — co sprawdzić?](#sec-12-2)
  - [Laboratorium sieciowe w Linuxie: plan pracy i testy usług](#sec-12-3)
- [Słownik najważniejszych pojęć, skrótów i protokołów](#sec-13)
  - [ACL](#term-access-control-list)
  - [ARP](#term-arp)
  - [AS](#term-as)
  - [ASN](#term-asn)
  - [BGP](#term-bgp)
  - [BPDU](#term-bpdu)
  - [CAM](#term-cam)
  - [FDB](#term-fdb)
  - [CIDR](#term-cidr)
  - [CRC](#term-crc)
  - [FCS](#term-fcs)
  - [CSMA/CD](#term-csmacd)
  - [DHCP](#term-dhcp)
  - [DNS](#term-dns)
  - [EtherType](#term-ethertype)
  - [FIB](#term-fib)
  - [ICMP](#term-icmp)
  - [IGMP](#term-igmp)
  - [IPsec](#term-ipsec)
  - [MAC](#term-mac)
  - [MACsec](#term-macsec)
  - [MPLS](#term-mpls)
  - [MSS](#term-mss)
  - [MTU](#term-mtu)
  - [NAT](#term-nat)
  - [PAT](#term-pat)
  - [NDP](#term-ndp)
  - [NGFW](#term-ngfw)
  - [NOC](#term-noc)
  - [OSPF](#term-ospf)
  - [PDU](#term-pdu)
  - [RFC](#term-rfc)
  - [RSTP](#term-rstp)
  - [SFD](#term-sfd)
  - [STP](#term-stp)
  - [VLAN](#term-vlan)
  - [VPLS](#term-vpls)
  - [VXLAN](#term-vxlan)
  - [WAF](#term-waf)
  - [Unicast](#term-unicast)
  - [Broadcast](#term-broadcast)
  - [Multicast](#term-multicast)
- [Najważniejsze informacje i zagadnienia do powtórki](#sec-14)
  - [Samodzielne opracowanie zagadnień wskazanych na wykładach](#samodzielne-opracowanie-zagadnień-wskazanych-na-wykładach)
    - [Warstwa fizyczna, logiczne interfejsy i VLAN](#warstwa-fizyczna-logiczne-interfejsy-i-vlan)
    - [Jak router wybiera trasę: prefiks, metryka, AD i zbieżność](#jak-router-wybiera-trasę-prefiks-metryka-ad-i-zbieżność)
    - [OSPF: obszary, role, sąsiedztwo i koszt](#ospf-obszary-role-sąsiedztwo-i-koszt)
    - [BGP: domeny, sesja, atrybuty i filtry](#bgp-domeny-sesja-atrybuty-i-filtry)
    - [Tranzyt, peering, IXP i koszty połączenia](#tranzyt-peering-ixp-i-koszty-połączenia)
    - [Weryfikacja schematów ADD3: co da się wywnioskować](#weryfikacja-schematów-add3-co-da-się-wywnioskować)
    - [Uzupełnienie: IPv6, DNS i diagnostyka w praktyce](#uzupełnienie-ipv6-dns-i-diagnostyka-w-praktyce)
- [Pytania powracające, przewidywanie kolejnych zajęć i temat dodatkowy](#sec-15)
  - [Pytania, do których prowadzący regularnie wraca](#pytania-do-których-prowadzący-regularnie-wraca)
  - [Co wynika z kontekstu kolejnych wykładów](#co-wynika-z-kontekstu-kolejnych-wykładów)
  - [Co może paść na początku kolejnego wykładu](#co-może-paść-na-początku-kolejnego-wykładu)
  - [Temat dodatkowy: od wymagań klienta do bezpiecznej sesji BGP](#temat-dodatkowy-od-wymagań-klienta-do-bezpiecznej-sesji-bgp)
- [Korekty materiałów wejściowych](#sec-16)
- [Źródła i literatura](#sec-17)

## Wprowadzenie do przedmiotu i architektury sieci komputerowych <a id="sec-1"></a>

### Zakres opracowania i hierarchia źródeł <a id="sec-1-1"></a>

Podręcznik opracowano w odniesieniu do karty przedmiotu **Technologie sieciowe B1-16** z roku akademickiego 2024/2025. Sylabus wskazuje 30 godzin wykładu i 30 godzin laboratorium; wymienia m.in. podstawy TCP/IP, topologie i media, ramki, adresację, ARP, ICMP/IGMP, DHCP, DNS, NAT, UDP, fragmentację IP oraz zarządzanie połączeniem TCP. Program laboratorium obejmuje Linux, adresację, DNS, filtrowanie pakietów, Apache2/Nginx, współdzielenie zasobów i szyfrowaną administrację zdalną. Tematy wykładu zmapowano w pliku `Technologie_sieciowe_B1-16_ZAKRES.md`; wybrane ćwiczenia laboratoryjne opisano w rozdziale 12, a szczegółowe konfiguracje zależą od środowiska zajęć.

- **Treści wyraźnie obecne w wykładach lub na tablicy:** model OSI, ramka Ethernet i EtherType, adresy MAC i ARP, switching, VLAN-y i STP, adresowanie IPv4, maski i podsieci, routing statyczny, diagnostyka DNS w Linuksie oraz praktyka zmian w sieci.
- **Treści z haseł lub materiałów pomocniczych:** IPv6, OSPF, MPLS/VPLS, typy złączy, światłowody, Anycast, MACsec, ACL, NAT64 oraz dystanse administracyjne.
- **Uzupełnienia techniczne w tym dokumencie:** ICMP/IGMP, DHCP, szczegóły TCP/UDP, DNS, fragmentacja, SLAAC, NAT/PAT i źródła standardów. Ich obecność w poprzednim kompendium nie potwierdza, że każdy z tych punktów jest wymagany na egzaminie.

W części egzaminacyjnej oznaczam jako szczególnie podkreślane wyłącznie zagadnienia powtarzane w dostępnych transkrypcjach lub notatkach. To wskazówka do nauki, nie gwarancja zakresu egzaminu.

### Geneza internetu, ARPANET i dokumenty RFC <a id="sec-1-2"></a>

ARPANET, uruchomiony w 1969 r. przez ARPA, był wczesną siecią z komutacją pakietów i jednym z ważnych poprzedników Internetu. Nie należy utożsamiać go z pierwszą w historii siecią komputerową ani z całym Internetem.

- **Narodziny poczty elektronicznej (1971 r.):** Inżynier Ray Tomlinson z firmy BBN wysłał w sieci ARPANET pierwszą sieciową wiadomość e-mail pomiędzy dwoma oddzielnymi komputerami, wprowadzając znak @ (małpa) jako separator nazwy użytkownika od nazwy komputera-hosta (użytkownik@host).

- **Flag Day – 1 stycznia 1983 r.:** ARPANET oficjalnie zastąpił wcześniejszy protokół NCP (Network Control Protocol) stosem protokołów TCP/IP (opracowanym przez Vintona Cerfa i Boba Kahna). Datę tę uznaje się za techniczny początek współczesnego internetu.

- **Dokumenty RFC (Request for Comments):** Seria oficjalnych publikacji technicznych i informacyjnych opisujących protokoły, standardy i procedury internetu, zapoczątkowana w 1969 roku (RFC 1 autorstwa Steve'a Crockera). Obecnie standardy rozwijane są w ramach organizacji IETF (Internet Engineering Task Force), a publikowane przez RFC Editor.

- **Zasada niezmienności RFC:** Opublikowanego tekstu RFC nie redaguje się w miejscu. Zmiany specyfikacji publikuje się w kolejnych RFC, które mogą dokument oznaczać jako *Updates* albo *Obsoletes*. Do istniejących RFC mogą być też publikowane erraty, dlatego przy pracy ze standardem sprawdza się jego aktualny status w RFC Editor.

| **Protokół / Standard**                        | **Aktualny dokument RFC** | **Status / Uwagi techniczne**                                      |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------ |
| **IPv4 (Internet Protocol v4)**                | RFC 791                   | Podstawowy protokół warstwy sieciowej (32-bitowy).                 |
| **ICMPv4**                                     | RFC 792                   | Komunikaty diagnostyczne i błędów dla IPv4.                        |
| **ARP (Address Resolution Protocol)**          | RFC 826                   | Odwzorowanie adresów IPv4 (L3) na adresy MAC (L2).                 |
| **UDP (User Datagram Protocol)**               | RFC 768                   | Bezpołączeniowy protokół warstwy transportowej.                    |
| **DNS (Domain Name System)**                   | RFC 1034, RFC 1035        | Koncepcja i implementacja systemu nazw domenowych.                 |
| **Adresacja prywatna IPv4**                    | RFC 1918                  | Pule 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.                    |
| **DHCP (Dynamic Host Configuration Protocol)** | RFC 2131                  | Dynamiczne przydzielanie konfiguracji sieciowej hostom.            |
| **OSPFv2**                                     | RFC 2328                  | Wewnętrzny protokół routingu stanu łącza (link-state) dla IPv4.    |
| **CIDR (Classless Inter-Domain Routing)**      | RFC 4632                  | Bezklasowy routing i adresacja międzydomenowa (zastąpił RFC 1519). |
| **IPv6 (Internet Protocol v6)**                | RFC 8200                  | Następca IPv4 (128-bitowy); zastąpił RFC 2460.                     |
| **HTTP (Semantyka)**                           | RFC 9110                  | Ujednolicona specyfikacja semantyki HTTP/1.1, HTTP/2 i HTTP/3.     |
| **TCP (Transmission Control Protocol)**        | RFC 9293                  | Skonsolidowana specyfikacja TCP; zastąpiła historyczny RFC 793.    |

### Organizacje zarządzające zasobami internetu <a id="sec-1-3"></a>

Globalna koordynacja unikalnych identyfikatorów sieciowych (adresów IP, numerów systemów autonomicznych ASN, stref głównych DNS) opiera się na strukturze hierarchicznej:

- **IANA (Internet Assigned Numbers Authority):** funkcje koordynujące globalne pule adresów IP, numery ASN, strefę główną DNS oraz rejestry numerów portów i parametrów protokołów. Rejestry portów publikuje IANA na podstawie procedur opisanych w RFC 6335.

- **RIR (Regional Internet Registry):** Pięć regionalnych rejestrów internetowych otrzymujących duże bloki adresowe od IANA. Dla Europy, Bliskiego Wschodu i części Azji Środkowej właściwym rejestrem jest RIPE NCC (Réseaux IP Européens Network Coordination Centre) z siedzibą w Amsterdamie.

- **LIR (Local Internet Registry):** Lokalny rejestr internetowy (zazwyczaj operator telekomunikacyjny, dostawca ISP, uczelnia lub duże przedsiębiorstwo), który jest członkiem RIR (np. RIPE NCC), otrzymuje od niego pule adresów IP oraz numery AS i przydziela je swoim klientom końcowym lub infrastrukturze.

#### Hierarchia przydziału zasobów internetowych <a id="sec-1-3-1"></a>

**Diagram 1.3-A — Hierarchia przydziału zasobów Internetu.** <a id="fig-diagram-1-3-a-hierarchia-przydzia-u-zasob-w-internetu"></a>

```mermaid
flowchart TD
  IANA["IANA: koordynacja globalnych pul"] --> RIR1["RIR: rejestr regionalny"]
  IANA --> RIR2["RIR: pozostałe regiony"]
  RIR1 --> LIR["LIR: lokalny rejestr / operator"]
  LIR --> ORG["Organizacja / klient"]
  RIR2 --> ORG2["Organizacja w innym regionie"]
```

Schemat pokazuje poziomy koordynacji i przydziału, a nie trasę, którą przechodzi pakiet. IANA koordynuje globalne pule adresów i ASN oraz utrzymuje rejestry parametrów protokołów. Regionalny rejestr (RIR) zarządza zasobami w swoim regionie. Lokalny rejestr (LIR), często operator lub instytucja, otrzymuje lub zarządza zasobami zgodnie z polityką RIR i może przydzielać je dalej klientom. Nie każda organizacja końcowa jest LIR; może otrzymać zasoby bezpośrednio od operatora. Dla Europy właściwym RIR jest RIPE NCC.

**Schemat źródłowy S1 — Hierarchia IANA, RIR, LIR i organizacji.** <a id="fig-schemat-r-d-owy-s1-hierarchia-iana-rir-lir-i-organizacji"></a> Rysunek pokazuje dwa możliwe poziomy dojścia od RIR: przez LIR do organizacji końcowej albo bezpośrednio do organizacji. Strzałki przedstawiają hierarchię administracyjną przydziału zasobów, nie połączenia sieciowe. Oznaczenie „EU” należy czytać jako przykładową organizację/użytkownika końcowego, a nie formalny szczebel rejestru. W praktyce ścieżka przydziału zależy od polityki danego RIR i statusu organizacji.


<p align="center"><img alt="Schemat źródłowy S1: hierarchia IANA, RIR, LIR i organizacji końcowej" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NDAgNTIwIiB3aWR0aD0iNjQwIiBoZWlnaHQ9IjUyMCIgcm9sZT0iaW1nIiBhcmlhLWxhYmVsbGVkYnk9InRpdGxlMSBkZXNjMSI+CiAgPHRpdGxlIGlkPSJ0aXRsZTEiPkhpZXJhcmNoaWEgSUFOQSwgUklSLCBMSVIsIEVVPC90aXRsZT4KICA8ZGVzYyBpZD0iZGVzYzEiPlNjaGVtYXQgeiB0YWJsaWN5IHByemVkc3Rhd2lhasSFY3kgcG/FgsSFY3plbmlhIG9kIElBTkEgZG8gZHfDs2NoIGdhxYLEmXppOiBSSVIgLSBMSVIgLSBFVSBvcmF6IFJJUiAtIEVVLjwvZGVzYz4KICA8ZGVmcz4KICAgIDxzdHlsZT4KICAgICAgLmJnIHsgZmlsbDogI2ZmZmZmZjsgfQogICAgICAuYm94IHsgZmlsbDogI2U4ZjJmYzsgc3Ryb2tlOiAjMGI2M2NlOyBzdHJva2Utd2lkdGg6IDIuMjsgcng6IDg7IH0KICAgICAgLmxibCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAyMnB4OyBmb250LXdlaWdodDogNTAwOyBmaWxsOiAjMWQ0ZWQ4OyB0ZXh0LWFuY2hvcjogbWlkZGxlOyBkb21pbmFudC1iYXNlbGluZTogY2VudHJhbDsgfQogICAgICAubGluZSB7IHN0cm9rZTogIzMzNDE1NTsgc3Ryb2tlLXdpZHRoOiAyLjI7IGZpbGw6IG5vbmU7IH0KICAgIDwvc3R5bGU+CiAgPC9kZWZzPgogIDxyZWN0IGNsYXNzPSJiZyIgeD0iMCIgeT0iMCIgd2lkdGg9IjY0MCIgaGVpZ2h0PSI1MjAiIC8+CgogIAogIDxsaW5lIGNsYXNzPSJsaW5lIiB4MT0iMjc1IiB5MT0iMTAwIiB4Mj0iMTk1IiB5Mj0iMTY1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5lIiB4MT0iMzY1IiB5MT0iMTAwIiB4Mj0iNDQ1IiB5Mj0iMTg1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5lIiB4MT0iMTk1IiB5MT0iMjM1IiB4Mj0iMTk1IiB5Mj0iMjg1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5lIiB4MT0iMTk1IiB5MT0iMzU1IiB4Mj0iMTk1IiB5Mj0iNDA1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5lIiB4MT0iNDQ1IiB5MT0iMjU1IiB4Mj0iNDQ1IiB5Mj0iMzE1IiAvPgoKICAKICA8cmVjdCBjbGFzcz0iYm94IiB4PSIyMzUiIHk9IjMyIiB3aWR0aD0iMTcwIiBoZWlnaHQ9IjY4IiAvPgogIDx0ZXh0IGNsYXNzPSJsYmwiIHg9IjMyMCIgeT0iNjYiPklBTkE8L3RleHQ+CgogIAogIDxyZWN0IGNsYXNzPSJib3giIHg9IjE0MCIgeT0iMTY1IiB3aWR0aD0iMTEwIiBoZWlnaHQ9IjcwIiAvPgogIDx0ZXh0IGNsYXNzPSJsYmwiIHg9IjE5NSIgeT0iMjAwIj5SSVI8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJib3giIHg9IjE0MCIgeT0iMjg1IiB3aWR0aD0iMTEwIiBoZWlnaHQ9IjcwIiAvPgogIDx0ZXh0IGNsYXNzPSJsYmwiIHg9IjE5NSIgeT0iMzIwIj5MSVI8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJib3giIHg9IjE0MCIgeT0iNDA1IiB3aWR0aD0iMTEwIiBoZWlnaHQ9IjcwIiAvPgogIDx0ZXh0IGNsYXNzPSJsYmwiIHg9IjE5NSIgeT0iNDQwIj5FVTwvdGV4dD4KCiAgCiAgPHJlY3QgY2xhc3M9ImJveCIgeD0iMzkwIiB5PSIxODUiIHdpZHRoPSIxMTAiIGhlaWdodD0iNzAiIC8+CiAgPHRleHQgY2xhc3M9ImxibCIgeD0iNDQ1IiB5PSIyMjAiPlJJUjwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImJveCIgeD0iMzkwIiB5PSIzMTUiIHdpZHRoPSIxMTAiIGhlaWdodD0iNzAiIC8+CiAgPHRleHQgY2xhc3M9ImxibCIgeD0iNDQ1IiB5PSIzNTAiPkVVPC90ZXh0Pgo8L3N2Zz4=" /></p>

### Klasyfikacja sieci ze względu na zasięg geograficzny <a id="sec-1-4"></a>

| **Skrót i pełna nazwa**             | **Zasięg przestrzenny**                | **Charakterystyka i przykładowe technologie**                                                                                                                             |
| ----------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PAN (Personal Area Network)**     | Do kilku metrów (1–10 m)               | Sieć osobista łącząca urządzenia wokół jednego użytkownika (smartfon, słuchawki, zegarek). Standardy: IEEE 802.15 (Bluetooth, ZigBee), NFC, USB, IrDA.                    |
| **LAN (Local Area Network)**        | Pomieszczenie, budynek (do kilkuset m) | Sieć lokalna zarządzana przez jedną organizację, charakteryzująca się dużą przepustowością i niskimi opóźnieniami. Standardy: Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11). |
| **WLAN (Wireless LAN)**             | Budynek, biuro (dziesiątki metrów)     | Bezprzewodowa odmiana sieci lokalnej oparta na falach radiowych w standardzie IEEE 802.11 (Wi-Fi 4/5/6/7).                                                                |
| **CAN (Campus Area Network)**       | Zespół budynków (do kilku km)          | Sieć kampusowa (np. miasteczko akademickie, kompleks fabryczny) łącząca kilka sieci LAN za pomocą własnej infrastruktury światłowodowej.                                  |
| **MAN (Metropolitan Area Network)** | Obszar miasta (do kilkudziesięciu km)  | Sieć miejska łącząca oddziały instytucji lub sieci operatorskie w obrębie aglomeracji (np. pierścienie światłowodowe DWDM, Metro Ethernet).                               |
| **WAN (Wide Area Network)**         | Kraj, kontynent, świat                 | Sieć rozległa łącząca sieci LAN/MAN na dużych odległościach przy użyciu łączy dzierżawionych, MPLS, sieci komórkowych, kabli podmorskich i łączy satelitarnych.           |

### Najważniejsze informacje do zapamiętania

- Sylabus określa zakres nauczania; standardy i RFC opisują techniczne działanie protokołów.
- Internet powstał z połączenia wielu sieci używających wspólnych protokołów, a nie z jednej centralnej sieci.
- Podział PAN–LAN–CAN–MAN–WAN opisuje orientacyjny zasięg, a nie ścisłe limity technologiczne.

### Pytania kontrolne

**1. Czym różni się RFC od organizacji IETF?**

Odpowiedź: IETF jest społecznością standaryzacyjną rozwijającą protokoły internetowe. RFC to seria opublikowanych dokumentów, w których zapisuje się standardy, wyjaśnienia i informacje techniczne. Nie każdy RFC jest standardem.

**2. Kto przydziela zasoby IP i numery AS w regionie Europy?**

Odpowiedź: IANA koordynuje globalną przestrzeń numerów, a RIPE NCC jako regionalny rejestr internetowy przydziela zasoby w swoim regionie bezpośrednio lub przez LIR.

## Warstwa fizyczna, topologie i media transmisyjne <a id="sec-2"></a>

### Topologia fizyczna a topologia logiczna <a id="sec-2-1"></a>

Topologia sieci określa strukturę połączeń pomiędzy węzłami sieciowymi. W inżynierii sieciowej rozróżnia się dwa jej wymiary:

- **Topologia fizyczna:** rzeczywisty, fizyczny sposób ułożenia okablowania oraz rozmieszczenia urządzeń sieciowych (np. przewody biegnące od gniazdek ściennych do szafy krosowej).

- **Topologia logiczna:** sposób, w jaki sygnały i ramki danych przemieszczają się pomiędzy urządzeniami w sieci, niezależnie od fizycznego ułożenia kabli. Klasycznym przykładem rozbieżności jest sieć oparta na koncentratorze (hubie): fizycznie ma ona postać gwiazdy, lecz logicznie działa jak magistrala (wspólne medium współdzielone przez wszystkie stacje).

| **Topologia**                     | **Budowa i zasada działania**                                                                                                                     | **Zalety i wady**                                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Magistrala (Bus)**              | Wszystkie węzły podłączone do jednego wspólnego kabla koncentrycznego (10BASE2/10BASE5). Wymaga terminatorów na obu końcach.                      | Wady: awaria kabla głównego paraliżuje całą sieć; liczne kolizje (CSMA/CD). Rozwiązanie historyczne.                                                                |
| **Gwiazda (Star)**                | Każde urządzenie końcowe połączone dedykowanym kablem z urządzeniem centralnym (przełącznikiem lub hubem). Dominuje w sieciach LAN.               | Zalety: uszkodzenie jednego kabla odcina tylko jeden host; łatwa diagnostyka. Wady: awaria węzła centralnego unieruchamia cały segment.                             |
| **Drzewo (Tree / Hierarchiczna)** | Połączenie wielu topologii gwiazdy w strukturę hierarchiczną (przełącznik agregacyjny/rdzeniowy na szczycie oraz przełączniki dostępowe poniżej). | Zalety: wysoka skalowalność, ograniczenie ruchu rozgłoszeniowego i zalewania (flooding) do poszczególnych gałęzi. Standard w sieciach LAN \[Wykład\].               |
| **Pierścień (Ring)**              | Węzły połączone w zamkniętą pętlę; dane krążą w jednym lub dwóch kierunkach (np. Token Ring, FDDI, operatorskie pierścienie SDH/DWDM).            | Zalety: deterministyczny czas dostępu w sieciach z przekazywaniem żetonu. Wady: pojedyncze przerwanie przerywa pierścień (chyba że zastosowano pierścień podwójny). |
| **Siatka (Mesh)**                 | Full Mesh: każdy węzeł połączony z każdym innym (liczba łączy = n(n−1)/2). Partial Mesh: połączenia nadmiarowe tylko między kluczowymi węzłami.   | Zalety: najwyższa niezawodność i odporność na awarie. Wady: bardzo wysoki koszt i złożoność okablowania przy dużej liczbie węzłów.                                  |
| **Punkt–punkt (Point-to-Point)**  | Bezpośrednie połączenie dokładnie dwóch węzłów (np. łącze między dwoma routerami, radiolinia).                                                    | Zalety: pełna przepustowość dedykowana dla pary urządzeń, brak kolizji.                                                                                             |

**Rola terminatora w topologii magistrali:** Terminator to rezystor dopasowujący (o impedancji 50 Ω w historycznym Ethernecie 10BASE2 i 10BASE5 na kablu koncentrycznym), montowany na obu fizycznych końcach magistrali. Jego zadaniem jest pochłanianie energii sygnału elektrycznego docierającego do końca przewodu. Brak terminatora powoduje odbicie sygnału od końca kabla, nakładanie się fal i zakłócenie transmisji (ciągłe kolizje w całej sieci).

### Media transmisyjne i złącza kablowe <a id="sec-2-2"></a>

Medium transmisyjne to fizyczna droga, po której propaguje się sygnał niosący bity (impulsy elektryczne, fale świetlne lub fale elektromagnetyczne).

**Kable miedziane**

- **Skrętka komputerowa (Twisted Pair – UTP, FTP, STP, S/FTP):** Podstawowe medium w sieciach LAN. Składa się z 4 par skręconych żył miedzianych (skręcenie redukuje przesłuchy między parami – NEXT/FEXT oraz wpływ zakłóceń zewnętrznych). Kable dzieli się na kategorie: Cat 5e (do 1 Gb/s na 100 m), Cat 6 (do 1 Gb/s na 100 m, 10 Gb/s do 55 m), Cat 6A (10 Gb/s na 100 m), Cat 8 (25/40 Gb/s w centrach danych do 30 m). Zakończona wtykiem 8P8C potocznie nazywanym RJ45.

- **Standardy zaciskania T568A i T568B:** Określają kolejność żył we wtyku 8P8C (RJ45). Kabel prosty (straight-through) ma ten sam standard na obu końcach (np. T568B–T568B) i służy do łączenia urządzeń różnych typów (PC–switch, switch–router). Kabel krosowany (crossover) ma T568A na jednym końcu i T568B na drugim (zamiana par nadawczych z odbiorczymi) i służył do łączenia urządzeń tego samego typu (PC–PC, switch–switch). Współczesne interfejsy Gigabit Ethernet obsługują funkcję Auto-MDI/MDI-X, automatycznie dopasowującą polaryzację par.

- **Diody przy porcie Ethernet:** Mogą sygnalizować obecność łącza, aktywność, szybkość, zasilanie PoE albo stan błędu. Kolor żółty/bursztynowy i miganie nie mają jednego uniwersalnego znaczenia — zależą od modelu przełącznika i wybranego trybu diod. Przykładowo migająca zieleń oznacza ruch w części modeli Cisco, a bursztynowy może wskazywać m.in. zasilanie PoE lub blokadę portu przez STP. Sprawdź instrukcję konkretnego urządzenia; [dokumentacja Catalyst 1200](https://www.cisco.com/c/en/us/td/docs/switches/campus-lan-switches-access/Catalyst-1200-and-1300-Switches/Administration-Guide/catalyst-1200-admin-guide/get-to-know-your-switch.html) i [Catalyst IE3500](https://www.cisco.com/c/en/us/td/docs/IIOT/switches/ie3500h/hw-install-guide/b-ie3500h-hig/m-overview.html) pokazują różne mapowania stanów na diody.

- **Kabel koncentryczny (Coaxial):** Przewód z pojedynczą żyłą miedzianą otoczoną izolatorem, ekranem z oplotu i płaszczem zewnętrznym. Historycznie stosowany w sieciach Ethernet 10BASE5 (Gruby Ethernet, złącza N/transceivery) oraz 10BASE2 (Cienki Ethernet, kabel RG-58 50 Ω, złącza BNC i trójniki T). Obecnie wyparty z sieci LAN, stosowany w telewizji kablowej (DOCSIS) i instalacjach radiowych.

**Światłowody (Fiber Optic)**

Przewodzą sygnał w postaci impulsów światła (podczerwieni) wewnątrz szklanego lub plastikowego rdzenia otoczonego płaszczem o niższym współczynniku załamania światła (zjawisko całkowitego wewnętrznego odbicia). Są całkowicie odporne na zakłócenia elektromagnetyczne (EMI), nie przewodzą prądu (izolacja galwaniczna) i zapewniają ogromne przepustowości oraz zasięgi.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Parametr</strong></th>
<th><strong>Światłowód wielomodowy (MMF – Multi-Mode)</strong></th>
<th><strong>Światłowód jednomodowy (SMF – Single-Mode)</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Średnica rdzenia / płaszcza</strong></td>
<td>50 µm / 125 µm (OM2, OM3, OM4, OM5) lub 62,5 µm / 125 µm (OM1 – starszy)</td>
<td>ok. 9 µm (8–10 µm) / 125 µm (OS1, OS2)</td>
</tr>
<tr class="even">
<td><strong>Propagacja światła</strong></td>
<td>Wiele modów (promieni) biegnących pod różnymi kątami; występuje dyspersja modalna ograniczająca zasięg</td>
<td>Jeden mod (promień biegnący osiowo wzdłuż rdzenia); brak dyspersji modalnej</td>
</tr>
<tr class="odd">
<td><strong>Źródło światła</strong></td>
<td>Dioda LED lub laser VCSEL (tańsze transceivery)</td>
<td>Precyzyjny laser półprzewodnikowy (droższe transceivery)</td>
</tr>
<tr class="even">
<td><strong>Typowe długości fali</strong></td>
<td>850 nm (główna) oraz 1300 nm</td>
<td>1310 nm oraz 1550 nm (okna telekomunikacyjne o niskim tłumieniu)</td>
</tr>
<tr class="odd">
<td><strong>Typowe standardy i zasięgi</strong></td>
<td>1000BASE-SX (850 nm): do 550 m (OM2/OM3)<br />
10GBASE-SR (850 nm): 300 m (OM3), 400 m (OM4)</td>
<td>1000BASE-LX (1310 nm): do 5–10 km<br />
10GBASE-LR (1310 nm): do 10 km<br />
10GBASE-ER (1550 nm): do 40 km</td>
</tr>
<tr class="even">
<td><strong>Kolor powłoki patchcordu</strong></td>
<td>Pomarańczowy (OM1/OM2), turkusowy/aqua (OM3/OM4), limonkowy (OM5)</td>
<td>Żółty (OS1/OS2)</td>
</tr>
<tr class="odd">
<td><strong>Zastosowanie</strong></td>
<td>Wewnątrz budynków, serwerownie, połączenia szaf krosowych na krótkich dystansach</td>
<td>Połączenia między budynkami, sieci kampusowe, miejskie (MAN) i dalekosiężne (WAN)</td>
</tr>
</tbody>
</table>

- **Najpopularniejsze złącza światłowodowe:** LC (Lucent Connector – małe złącze zatrzaskowe, obecny standard w modułach SFP/SFP+/QSFP), SC (Subscriber Connector – kwadratowe złącze wciskane push-pull), ST (Straight Tip – okrągłe złącze bagnetowe, starsze instalacje), FC (gwintowane, odporne na wibracje), MPO/MTP (wielowłóknowe, stosowane w sieciach 40G/100G/400G). Ponadto rozróżnia się szlif czoła ferruli: UPC (niebieska obudowa, szlif płaski) oraz APC (zielona obudowa, szlif pod kątem 8° minimalizujący odbicia wsteczne).

### Jednostki przepustowości i obliczenia czasu transmisji <a id="sec-2-3"></a>

W telekomunikacji i sieciach komputerowych do określania przepustowości (bitrate) stosuje się zawsze przedrostki dziesiętne układu SI (potęgi liczby 10), a nie binarne (potęgi 2):

- **Przeliczniki przepustowości:** 1 kb/s = 1000 b/s; 1 Mb/s = 1000 kb/s = 10^6 b/s; 1 Gb/s = 1000 Mb/s = 10^9 b/s; 10 Gb/s = 10 000 Mb/s.

- **Bity (b) a bajty (B):** 1 bajt (B) = 8 bitów (b). Prędkość łącza podaje się w bitach na sekundę (Mb/s, Gb/s), natomiast rozmiar plików w bajtach (MB, GB). Aby przeliczyć przepustowość z Mb/s na MB/s, wartość dzielimy przez 8: 100 Mb/s = 12,5 MB/s; 1 Gb/s (1000 Mb/s) = 125 MB/s; 10 Gb/s = 1250 MB/s.

- **Wzór na minimalny teoretyczny czas przesłania pliku:** t \[s\] = (Rozmiar pliku w bitach) / (Przepustowość w b/s). Przykład: przesłanie pliku o rozmiarze 700 MB (dziesiętnie: 700 × 8 = 5600 Mb) przez łącze 100 Mb/s zajmie minimum 5600 / 100 = 56 sekund (w praktyce dłużej ze względu na narzut nagłówków Ethernet, IP i TCP – ok. 5–7%).

### Najważniejsze informacje do zapamiętania

- Topologia fizyczna opisuje połączenia kablowe i urządzenia; topologia logiczna opisuje sposób przepływu i segmentacji ruchu.
- Dobór kabla, włókna i złącza zależy od standardu Ethernet, odległości, przepustowości i użytego transceivera.
- Przepustowość podaje się w bitach na sekundę, a rozmiar danych w bajtach; 1 B = 8 bitów.

### Pytania kontrolne

**1. Czy gwiazda fizyczna zawsze oznacza gwiazdę logiczną?**

Odpowiedź: Nie. Fizyczne połączenia mogą tworzyć gwiazdę, a protokół lub konfiguracja może powodować przepływ logiczny przypominający inną topologię. Należy opisać osobno okablowanie i zachowanie transmisji.

**2. Jak oszacować czas przesłania pliku 100 MB przez 100 Mb/s?**

Odpowiedź: W idealnym uproszczeniu 100 MB to 800 Mb, więc 800 Mb ÷ 100 Mb/s = 8 s. Rzeczywisty czas jest dłuższy z powodu narzutów protokołów, zmienności łącza i innych ograniczeń.

## Modele referencyjne ISO/OSI i TCP/IP oraz klasyfikacja urządzeń <a id="sec-3"></a>

### Model odniesienia ISO/OSI (7 warstw) <a id="sec-3-1"></a>

Model ISO/OSI (Open Systems Interconnection, norma ISO/IEC 7498-1) jest teoretycznym modelem referencyjnym dzielącym komunikację sieciową na 7 hierarchicznych warstw. Każda warstwa świadczy usługi warstwie znajdującej się bezpośrednio nad nią i korzysta z usług warstwy leżącej poniżej. \[Wykład\] Znajomość wszystkich 7 warstw wraz z ich jednostkami danych (PDU) i protokołami jest absolutną podstawą egzaminacyjną oraz fundamentem diagnostyki sieciowej.

| Warstwa OSI     | Główna rola                                                                | PDU i przykłady                                                 |
| --------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------- |
| 7. Aplikacji    | Usługi sieciowe dostępne dla programów użytkownika                         | Dane; HTTP, DNS, SMTP                                           |
| 6. Prezentacji  | Reprezentacja, formatowanie, kodowanie i kompresja danych                  | Dane; funkcje tej warstwy często realizują biblioteki aplikacji |
| 5. Sesji        | Nawiązywanie, utrzymywanie i kończenie dialogu między aplikacjami          | Dane; funkcje sesji często są częścią aplikacji                 |
| 4. Transportowa | Komunikacja proces–proces, porty, segmentacja i — w TCP — kontrola dostawy | Segment TCP albo datagram UDP                                   |
| 3. Sieciowa     | Adresacja logiczna i przekazywanie pakietów między sieciami                | Pakiet IP; IPv4, IPv6, ICMP                                     |
| 2. Łącza danych | Dostarczenie ramek w lokalnym łączu, adresy MAC i wykrywanie błędów        | Ramka; Ethernet, 802.1Q, Wi-Fi                                  |
| 1. Fizyczna     | Przesyłanie sygnałów przez medium i określenie parametrów fizycznych łącza | Bity lub symbole; przewód, włókno, radio                        |

Podział protokołów na warstwy jest modelem dydaktycznym: współczesne implementacje mogą łączyć funkcje kilku warstw.

**Pozycja protokołu ARP:** \*Uwaga klasyfikacyjna dotycząca protokołu ARP: Protokół ARP (Address Resolution Protocol) operuje bezpośrednio wewnątrz ramek Ethernet (EtherType 0x0806), bez nagłówka IP, ale jego zadaniem jest odwzorowanie adresu warstwy 3 (IPv4) na adres warstwy 2 (MAC). Z tego względu klasyfikuje się go w warstwie 2 lub na styku warstw 2 i 3 (tzw. warstwa 2,5).

### Model TCP/IP (DoD) a model ISO/OSI <a id="sec-3-2"></a>

Praktyczny model internetu TCP/IP (opracowany dla Departamentu Obrony USA – DoD, opisany m.in. w RFC 1122) składa się z 4 warstw (w literaturze dydaktycznej spotyka się także wariant 5-warstwowy, rozdzielający warstwę dostępu do sieci na fizyczną i łącza danych):

- **4. Warstwa aplikacji (Application):** łączy funkcje warstw 5, 6 i 7 modelu ISO/OSI (HTTP, DNS, SSH, SMTP, DHCP).

- **3. Warstwa transportowa (Transport):** odpowiada warstwie 4 ISO/OSI (TCP, UDP).

- **2. Warstwa internetowa (Internet):** odpowiada warstwie 3 ISO/OSI (IPv4, IPv6, ICMP, protokoły routingu).

- **1. Warstwa dostępu do sieci (Network Access / Link):** łączy funkcje warstw 1 i 2 modelu ISO/OSI (Ethernet, Wi-Fi, ARP, sterowniki kart sieciowych).

### Enkapsulacja i dekapsulacja danych <a id="sec-3-3"></a>

Enkapsulacja to proces obudowywania danych pochodzących z wyższej warstwy nagłówkami (oraz ewentualnie stopką/sumą kontrolną) kolejnych niższych warstw podczas wysyłania informacji przez nadawcę. Odbiorca wykonuje proces odwrotny – dekapsulację (zdejmowanie nagłówków od L1 do L7).

| Etap nadawania                       | Co dodaje warstwa do danych                                                                                                       | Powstała jednostka            |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| L7–L5: aplikacja, prezentacja, sesja | Dane aplikacji, np. żądanie HTTP GET                                                                                              | Dane                          |
| L4: transport                        | Nagłówek TCP/UDP; np. TCP ma co najmniej 20 B bez opcji                                                                           | Segment TCP albo datagram UDP |
| L3: sieć                             | Nagłówek IPv4/IPv6; IPv4 ma co najmniej 20 B, podstawowy IPv6 ma 40 B                                                             | Pakiet IP                     |
| L2: łącze danych                     | Nagłówek Ethernet z adresami MAC i Type/Length/EtherType, opcjonalny tag VLAN oraz FCS; bez tagu nagłówek ma zwykle 14 B, FCS 4 B | Ramka Ethernet                |
| L1: fizyczna                         | Kodowanie ramki do sygnału; w Ethernet preambuła i SFD poprzedzają ramkę                                                          | Strumień bitów/symboli        |

Wartości w tabeli opisują typowe nagłówki bez opcji. Enkapsulacja dodaje informacje podczas wysyłania, a odbiorca wykonuje dekapsulację w kolejności od warstwy fizycznej ku aplikacji.

**Praktyczny przykład narzutu i MSS:** Przykład obliczenia narzutu (overhead) przy standardowym MTU = 1500 B: Przy MTU 1500 B, nagłówku IPv4 bez opcji (20 B) i nagłówku TCP bez opcji (20 B) typowa wartość MSS wynosi 1460 B. Dla podstawowego nagłówka IPv6 (40 B) i TCP (20 B) wynosi 1440 B. Każda strona ogłasza w opcji MSS wysyłanej w segmencie SYN maksymalny rozmiar danych TCP, jaki może odebrać; nadawca uwzględnia wartość ogłoszoną przez drugą stronę, więc limit może być inny w każdym kierunku. MSS nie obejmuje nagłówków IP ani TCP; opcje i nagłówki rozszerzeń mogą zmniejszyć ilość danych w pakiecie.

**Diagram 3.3-A — Enkapsulacja danych między warstwami modelu.** <a id="fig-diagram-3-3-a-enkapsulacja-danych-mi-dzy-warstwami-modelu"></a>

```mermaid
flowchart TB
  A["L7–L5 · dane aplikacji"]
  B["L4 · nagłówek TCP/UDP + dane<br/>segment TCP / datagram UDP"]
  C["L3 · nagłówek IPv4/IPv6 + PDU L4<br/>pakiet IP"]
  D["L2 · MAC + EtherType + pakiet IP + FCS<br/>ramka Ethernet"]
  E["L1 · kodowanie i sygnał w medium"]

  A -->|"enkapsulacja"| B
  B -->|"dodanie nagłówka IP"| C
  C -->|"dodanie nagłówka Ethernet i FCS"| D
  D -->|"transmisja"| E
  E -.->|"dekodowanie sygnału"| D
  D -.->|"dekapsulacja L2"| C
  C -.->|"dekapsulacja L3"| B
  B -.->|"dekapsulacja L4"| A
```

### Klasyfikacja urządzeń sieciowych według warstw \[Wykład\] <a id="sec-3-4"></a>

Urządzenia sieciowe klasyfikuje się według najwyższej warstwy modelu OSI, której nagłówki potrafią analizować i na podstawie której podejmują decyzje o przekazywaniu ruchu (nie jest to część samego modelu OSI, lecz praktyczna klasyfikacja inżynierska):

| **Warstwa**                  | **Urządzenia sieciowe**                                                       | **Kryterium podejmowania decyzji i funkcja**                                                                                                               |
| ---------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Warstwa 1 (Fizyczna)**     | Koncentrator (Hub), Wzmacniak (Repeater), Media konwerter                     | Regenerują i powielają sygnał elektryczny/optyczny na wszystkie pozostałe porty bez analizy zawartości ramki czy adresów MAC.                              |
| **Warstwa 2 (Łącza danych)** | Przełącznik (Switch L2), Most (Bridge), Punkt dostępowy (Access Point)        | Analizują nagłówek Ethernet (adresy MAC, tagi VLAN 802.1Q) i przekazują ramki wyłącznie na port docelowy na podstawie tablicy adresów MAC.                 |
| **Warstwa 3 (Sieciowa)**     | Router, Przełącznik warstwy 3 (Switch L3 / Multilayer Switch)                 | Analizują nagłówek IP (adresy źródłowe i docelowe IP) i wyznaczają trasę pakietu między różnymi sieciami/VLAN-ami w oparciu o tablicę routingu.            |
| **Warstwa 4 (Transportowa)** | Zapora sieciowa (Firewall stanowy / bezstanowy), Load Balancer L4             | Filtrują lub równoważą ruch na podstawie adresów IP oraz numerów portów TCP/UDP i stanu połączeń (tablica stanów sesji).                                   |
| **Warstwy 5–7 (Aplikacji)**  | NGFW (Next-Generation Firewall), WAF (Web Application Firewall), Serwer Proxy | Głęboka inspekcja pakietów (DPI), rozpoznawanie konkretnych aplikacji, systemy IPS/IDS, ochrona aplikacji webowych przed atakami SQL Injection, XSS, CSRF. |

### Najważniejsze informacje do zapamiętania

- Model OSI porządkuje komunikację w siedmiu warstwach; TCP/IP łączy je w mniejszą liczbę warstw.
- Każda warstwa dodaje własne informacje sterujące, a odbiorca usuwa je w odwrotnej kolejności.
- Urządzenia często realizują funkcje kilku warstw, więc przypisanie do jednej warstwy jest uproszczeniem dydaktycznym.

### Pytania kontrolne

**1. W jakiej kolejności host dodaje nagłówki podczas wysyłania danych?**

Odpowiedź: Dane aplikacji otrzymują nagłówek TCP lub UDP, następnie IP, a na końcu nagłówek i FCS ramki Ethernet. Na medium fizycznym ramka jest kodowana jako sygnał lub bity. Odbiorca wykonuje dekapsulację w kolejności odwrotnej.

**2. Dlaczego model OSI pomaga w diagnostyce?**

Odpowiedź: Pozwala rozdzielić problemy fizycznego łącza, Ethernetu, adresacji i routingu, transportu oraz aplikacji. Dzięki temu można testować warstwy od dołu i nie wyciągać wniosku o działaniu aplikacji tylko z tego, że odpowiada ping.

## Warstwa łącza danych: Ethernet, adresacja MAC i protokół ARP <a id="sec-4"></a>

### Budowa ramki Ethernet II oraz ramki tagowanej IEEE 802.1Q <a id="sec-4-1"></a>

Współczesne sieci lokalne wykorzystują format ramki Ethernet II (DIX) oraz jej rozszerzenie z tagowaniem VLAN zgodnie ze standardem IEEE 802.1Q. Schemat ramki był szczegółowo rysowany i omawiany na tablicy podczas wykładu \[Wykład / Tablica\].

#### Ramka Ethernet II bez znacznika VLAN <a id="sec-4-1-1"></a>

Diagram [Rysunek 4.1-A](#fig-rysunek-4-1-a-pola-nieotagowanej-ramki-ethernet-ii) pokazuje kolejność pól. Preambuła i SFD synchronizują odbiornik, ale rozmiar ramki Ethernet liczy się od docelowego adresu MAC do FCS. Szerokości pól na rysunku są poglądowe, a nie proporcjonalne do liczby bajtów.

**Rysunek 4.1-A — Pola nieotagowanej ramki Ethernet II.** <a id="fig-rysunek-4-1-a-pola-nieotagowanej-ramki-ethernet-ii"></a>

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="245" style="width:100%;height:auto;max-width:100%" viewBox="0 0 1000 245" role="img" aria-labelledby="ethernet-untagged-title">
<title id="ethernet-untagged-title">Ramka Ethernet II bez tagu VLAN</title>
<rect x="0" y="0" width="1000" height="245" fill="#ffffff"/>
<rect x="30" y="18" width="940" height="48" rx="8" fill="#eef3f8" stroke="#90a4ae" stroke-width="2"/>
<text x="500" y="48" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" fill="#263238">Przed ramką: preambuła 7 B + SFD 1 B — nie wlicza się ich do rozmiaru ramki</text>
<text x="40" y="96" font-family="Arial, sans-serif" font-size="16" font-weight="bold" fill="#263238">RAMKA ETHERNET II · od docelowego MAC do FCS</text>
<rect x="40" y="112" width="155" height="82" rx="6" fill="#1976d2"/>
<text x="117" y="145" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#ffffff"><tspan x="117">Docelowy MAC</tspan><tspan x="117" dy="23">6 B</tspan></text>
<rect x="195" y="112" width="155" height="82" fill="#42a5f5"/>
<text x="272" y="145" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#ffffff"><tspan x="272">Źródłowy MAC</tspan><tspan x="272" dy="23">6 B</tspan></text>
<rect x="350" y="112" width="110" height="82" fill="#26a69a"/>
<text x="405" y="145" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#ffffff"><tspan x="405">EtherType</tspan><tspan x="405" dy="23">2 B</tspan></text>
<rect x="460" y="112" width="405" height="82" fill="#80cbc4"/>
<text x="662" y="145" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#173b3a"><tspan x="662">Dane + ewentualne dopełnienie</tspan><tspan x="662" dy="23">46–1500 B</tspan></text>
<rect x="865" y="112" width="95" height="82" rx="6" fill="#ef6c00"/>
<text x="912" y="145" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#ffffff"><tspan x="912">FCS</tspan><tspan x="912" dy="23">4 B</tspan></text>
<text x="500" y="226" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#37474f">Minimum 64 B · maksimum 1518 B · pola nie są narysowane w skali</text>
</svg>
</div>

#### Ramka z opcjonalnym tagiem VLAN 802.1Q <a id="sec-4-1-2"></a>

Na [Rysunku 4.1-B](#fig-rysunek-4-1-b-po-o-enie-tagu-802-1q-w-ramce-ethernet) widać, że w ramce tagowanej czterobajtowy tag pojawia się **po źródłowym MAC, przed EtherType**. W tagu znajdują się TPID (zwykle `0x8100`) i TCI, które przenosi m.in. priorytet PCP, bit DEI oraz identyfikator VID. Więcej o konfiguracji VLAN i portach access/trunk opisano w [sekcji VLAN](#sec-5-4); pola ramki widać na [Rysunku 4.1-B](#fig-rysunek-4-1-b-po-o-enie-tagu-802-1q-w-ramce-ethernet).

**Rysunek 4.1-B — Położenie tagu 802.1Q w ramce Ethernet.** <a id="fig-rysunek-4-1-b-po-o-enie-tagu-802-1q-w-ramce-ethernet"></a>

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="275" style="width:100%;height:auto;max-width:100%" viewBox="0 0 1000 275" role="img" aria-labelledby="ethernet-vlan-title">
<title id="ethernet-vlan-title">Ramka Ethernet z opcjonalnym tagiem IEEE 802.1Q VLAN</title>
<rect x="0" y="0" width="1000" height="275" fill="#ffffff"/>
<rect x="30" y="16" width="940" height="42" rx="8" fill="#eef3f8" stroke="#90a4ae" stroke-width="2"/>
<text x="500" y="43" text-anchor="middle" font-family="Arial, sans-serif" font-size="16" fill="#263238">Preambuła 7 B + SFD 1 B poprzedzają ramkę i nie wchodzą do jej rozmiaru</text>
<text x="40" y="88" font-family="Arial, sans-serif" font-size="16" font-weight="bold" fill="#263238">RAMKA TAGOWANA · tag 802.1Q jest polem opcjonalnym</text>
<rect x="40" y="103" width="130" height="88" rx="6" fill="#1976d2"/>
<text x="105" y="137" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#ffffff"><tspan x="105">Docelowy MAC</tspan><tspan x="105" dy="22">6 B</tspan></text>
<rect x="170" y="103" width="130" height="88" fill="#42a5f5"/>
<text x="235" y="137" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#ffffff"><tspan x="235">Źródłowy MAC</tspan><tspan x="235" dy="22">6 B</tspan></text>
<rect x="300" y="103" width="190" height="88" fill="#f9a825" stroke="#e65100" stroke-width="3"/>
<text x="395" y="128" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" font-weight="bold" fill="#3e2723"><tspan x="395">OPCJONALNY TAG VLAN · 4 B</tspan><tspan x="395" dy="20">TPID 2 B + TCI 2 B</tspan><tspan x="395" dy="20">PCP 3 b · DEI 1 b · VID 12 b</tspan></text>
<rect x="490" y="103" width="105" height="88" fill="#26a69a"/>
<text x="542" y="137" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#ffffff"><tspan x="542">EtherType</tspan><tspan x="542" dy="22">2 B</tspan></text>
<rect x="595" y="103" width="285" height="88" fill="#80cbc4"/>
<text x="737" y="137" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#173b3a"><tspan x="737">Dane + dopełnienie</tspan><tspan x="737" dy="22">46–1500 B</tspan></text>
<rect x="880" y="103" width="80" height="88" rx="6" fill="#ef6c00"/>
<text x="920" y="137" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#ffffff"><tspan x="920">FCS</tspan><tspan x="920" dy="22">4 B</tspan></text>
<text x="500" y="224" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#37474f">Ramka z jednym tagiem: minimum 68 B · maksimum 1522 B</text>
<text x="500" y="251" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#546e7a">Szerokości pól są poglądowe; poprawna kolejność pól jest zachowana.</text>
</svg>
</div>

| **Pole ramki**                           | **Rozmiar**         | **Opis i funkcja techniczna**                                                                                                                                                                                                                                                                            |
| ---------------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Preambuła (Preamble)**                 | 7 bajtów            | Siedem bajtów o transmitowanym wzorcu bitowym 10101010; każdy odpowiada oktetowi 0x55 przy transmisji najmłodszego bitu jako pierwszego. Służy do synchronizacji odbiornika.                                                                                                                             |
| **SFD (Start Frame Delimiter)**          | 1 bajt              | Wzorzec bitowy 10101011; w zapisie oktetu przy transmisji najmłodszego bitu jako pierwszego odpowiada 0xD5. Sygnalizuje koniec preambuły i początek właściwej ramki.                                                                                                                                     |
| **Docelowy adres MAC (Destination MAC)** | 6 bajtów (48 bitów) | Adres fizyczny odbiorcy (unicast, multicast lub broadcast FF:FF:FF:FF:FF:FF). Umieszczony na początku, aby karta sieciowa mogła natychmiast ocenić, czy ramka jest adresowana do niej.                                                                                                                   |
| **Źródłowy adres MAC (Source MAC)**      | 6 bajtów (48 bitów) | Adres fizyczny nadawcy ramki (zawsze adres unicast). Na jego podstawie przełączniki uczą się lokalizacji hostów.                                                                                                                                                                                         |
| **Tag IEEE 802.1Q (opcjonalny)**         | 4 bajty (32 bity)   | Występuje tylko w ramkach tagowanych (VLAN). Składa się z TPID = 0x8100 (2 B) oraz TCI (2 B: 3 bity priorytetu PCP, 1 bit DEI, 12 bitów identyfikatora VLAN ID).                                                                                                                                         |
| **EtherType (Typ protokołu)**            | 2 bajty             | Identyfikuje protokół warstwy wyższej zamknięty w polu danych. Wartości \>= 0x0600 (1536) oznaczają EtherType (Ethernet II); wartości \<= 1500 oznaczają długość danych w ramce IEEE 802.3.                                                                                                              |
| **Dane (Payload)**                       | 46 – 1500 bajtów    | Pakiet warstwy wyższej (np. pakiet IPv4, IPv6, komunikat ARP). Jeśli dane są krótsze od minimalnego pola danych Ethernet, dołączane jest dopełnienie. Komunikat ARP Ethernet/IPv4 ma 28 B, więc typowo dopełnienie ma 18 B. Rozmiary ramek liczymy od adresu docelowego MAC do FCS, bez preambuły i SFD. |
| **FCS (Frame Check Sequence)**           | 4 bajty (32 bity)   | Suma kontrolna CRC-32 obliczana dla pól od Docelowego MAC do pola Dane. Odbiorca przelicza CRC; niezgodność powoduje natychmiastowe odrzucenie ramki bez retransmisji w L2.                                                                                                                              |

#### EtherType i TPID <a id="sec-4-1-3"></a>

Hasła: [EtherType](#term-ethertype), [FCS](#term-fcs), [CRC](#term-crc).

| Pole / wartość     | Znaczenie                                                                                                  |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| EtherType `0x0800` | IPv4                                                                                                       |
| EtherType `0x0806` | ARP                                                                                                        |
| EtherType `0x86DD` | IPv6; poprawna wartość to `0x86DD`, nie `0x08DD`                                                           |
| TPID `0x8100`      | Typowy tag IEEE 802.1Q; to identyfikator tagu VLAN, a nie EtherType przenoszonego wewnątrz niego protokołu |
| TPID `0x88A8`      | Provider Bridging / QinQ — zewnętrzny tag usługi w typowej konfiguracji                                    |
| EtherType `0x8847` | MPLS unicast                                                                                               |

#### Rozmiary ramek Ethernet <a id="sec-4-1-4"></a>

Poniższe wartości liczą ramkę od docelowego MAC do FCS; nie obejmują preambuły, SFD ani przerwy międzyramkowej.

| Ramka                  | Minimum | Maksimum | Składniki rozmiaru                                                                 |
| ---------------------- | -------:| --------:| ---------------------------------------------------------------------------------- |
| Nietagowana            | 64 B    | 1518 B   | 6 B MAC docelowy + 6 B MAC źródłowy + 2 B Type/Length + 46–1500 B danych + 4 B FCS |
| Z jednym tagiem 802.1Q | 68 B    | 1522 B   | Jak wyżej, plus 4 B tagu                                                           |

Błąd FCS/CRC oznacza, że kontrola integralności ramki nie zgadza się z jej zawartością; przyczynę diagnozuje się m.in. w kablu, transceiverze, porcie lub innym elemencie łącza.

> [!IMPORTANT]
> **MATERIAŁ DO SAMODZIELNEGO PRZYGOTOWANIA** — prowadzący prosił o zapamiętanie wartości EtherType oraz portów znanych usług. Tabela wyjaśnia, co identyfikują te wartości; [porty usług](#sec-9-3) znajdują się w rozdziale 9. Enkapsulację ramki opisuje [sekcja 3.3](#sec-3-3), a porty access/trunk i znaczenie VLAN — [sekcja 5.4](#sec-5-4).

### MTU i ramki Jumbo (Jumbo Frames) <a id="sec-4-2"></a>

MTU (Maximum Transmission Unit) to maksymalny rozmiar jednostki danych warstwy sieciowej (pakietu IP – czyli pola Payload ramki Ethernet), jaki dany interfejs może przesłać w pojedynczej ramce bez konieczności fragmentacji. Standardowe MTU w sieciach Ethernet wynosi 1500 bajtów. Dodanie 4-bajtowego tagu 802.1Q zwiększa całkowity rozmiar ramki do 1522 B, ale NIE zmienia wartości MTU (nadal mieści się 1500 B danych IP).

Ramka Jumbo to ramka Ethernet z ładunkiem większym niż standardowe 1500 B; często spotykanym ustawieniem jest MTU 9000 B, ale nie jest to jedna obowiązkowa wartość standardu. Większe MTU może ograniczyć narzut względny lub pomóc przenosić enkapsulowane pakiety. Wszystkie interfejsy i urządzenia na ścieżce muszą obsłużyć wymagany rozmiar. Przełącznik L2 nie fragmentuje pakietu IP: zbyt duża ramka może zostać odrzucona, a mechanizm PMTUD musi otrzymać odpowiednią informację zwrotną.

**Konfiguracja w Linux:** Polecenie konfiguracji MTU w systemie Linux: ip link set dev eth0 mtu 9000

### Adres fizyczny MAC (Media Access Control) <a id="sec-4-3"></a>

Adres MAC (standardy IEEE 802) to 48-bitowy (6-bajtowy) identyfikator interfejsu sieciowego, zapisywany w postaci 12 cyfr szesnastkowych (np. 08:00:27:3A:BC:10 lub 08-00-27-3A-BC-10). Adresy globalnie administrowane są przydzielane z bloków IEEE, ale adres lokalnie administrowany, wirtualny lub losowy nie musi być unikalny w skali świata.

- **Struktura adresu MAC:** W typowym bloku MA-L (dawniej OUI-24) pierwsze 24 bity identyfikują przydzieloną organizację, a pozostałe 24 bity tworzą część adresu przypisywaną przez właściciela bloku (np. `08:00:27` jest blokiem Oracle/VirtualBox, `00:50:56` VMware). IEEE przydziela również bloki MA-M z prefiksem 28-bitowym i MA-S z prefiksem 36-bitowym, dlatego podział „3 oktety producenta + 3 oktety numeru urządzenia” jest częstym uproszczeniem, a nie regułą dla każdego adresu. W adresach lokalnie administrowanych prefiks nie musi wskazywać producenta. [IEEE Registration Authority opisuje bloki MA-L, MA-M i MA-S](https://standards.ieee.org/products-programs/regauth/mac/).

- **Dwa specjalne bity w pierwszym oktecie (najmłodsze bity pierwszego bajtu):** Najmłodszy bit (bit I/G – Individual/Group): 0 oznacza adres Unicast (indywidualny), 1 oznacza adres grupowy (Multicast lub Broadcast). Drugi najmłodszy bit (bit U/L – Universal/Local): 0 oznacza adres globalnie unikalny wypalony przez producenta (burned-in address), 1 oznacza adres administrowany lokalnie (np. zmieniony ręcznie przez administratora, wygenerowany przez wirtualizator, losowy adres MAC w smartfonie lub wirtualny adres klastra HA, np. FortiGate \[Wykład\]).

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Tryb transmisji L2</strong></th>
<th><strong>Reguła rozpoznania adresu MAC</strong></th>
<th><strong>Zakres / Przykład adresu MAC</strong></th>
<th><strong>Odpowiednik w warstwie 3 (IPv4 / IPv6)</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Unicast<br />
(pojedynczy odbiorca)</strong></td>
<td>Bit I/G = 0 (druga cyfra szesnastkowa pierwszego oktetu jest parzysta: 0, 2, 4, 6, 8, A, C, E)</td>
<td>08:00:27:AB:CD:EF<br />
00:1A:2B:3C:4D:5E</td>
<td>Adres pojedynczego hosta, np. 192.168.1.10 lub 2001:db8::10</td>
</tr>
<tr class="even">
<td><strong>Multicast<br />
(grupa odbiorców)</strong></td>
<td>Bit I/G = 1 (druga cyfra szesnastkowa pierwszego oktetu jest nieparzysta: 1, 3, 5, 7, 9, B, D, F)</td>
<td>IPv4: 01:00:5E:00:00:00 – 01:00:5E:7F:FF:FF<br />
IPv6: 33:33:00:00:00:00 – 33:33:FF:FF:FF:FF<br />
STP BPDU: 01:80:C2:00:00:00</td>
<td>IPv4: 224.0.0.0/4 (np. 224.0.0.5 OSPF -&gt; 01:00:5E:00:00:05)<br />
IPv6: ff00::/8 (np. ff02::1 -&gt; 33:33:00:00:00:01)</td>
</tr>
<tr class="odd">
<td><strong>Broadcast<br />
(wszyscy w LAN)</strong></td>
<td>Wszystkie 48 bitów ustawione na 1</td>
<td>FF:FF:FF:FF:FF:FF</td>
<td>IPv4: 255.255.255.255 lub rozgłoszeniowy adres podsieci (np. 192.168.1.255/24).<br />
IPv6: BRAK (zastąpiony przez multicast ff02::1)</td>
</tr>
</tbody>
</table>

### Protokół ARP (Address Resolution Protocol) oraz NDP <a id="sec-4-4"></a>

Protokół ARP (RFC 826) służy do dynamicznego odnajdywania adresu fizycznego MAC odpowiadającego znanemu adresowi IPv4 w obrębie tej samej sieci lokalnej (domeny rozgłoszeniowej). Komunikaty ARP przenoszone są bezpośrednio w ramkach Ethernet z polem EtherType = 0x0806 (bez nagłówka IP; rozmiar komunikatu ARP dla Ethernet/IPv4 wynosi 28 bajtów, więc ramka jest uzupełniana zerami o 18 B do minimalnych 64 B).

**Zasada działania ARP:** Przebieg działania ARP krok po kroku:

- **Krok 1 – Sprawdzenie pamięci podręcznej (ARP Cache):** Host A chce wysłać pakiet IP do hosta B (w tej samej podsieci) lub do bramy domyślnej (jeśli host B jest w innej sieci). Host A sprawdza swoją tablicę ARP (ip neigh / arp -n). Jeśli wpis istnieje, przechodzi do wysłania ramki.

- **Krok 2 – ARP Request (Broadcast):** Jeśli wpisu brak, host A wysyła rozgłoszeniową ramkę Ethernet (Docelowy MAC: FF:FF:FF:FF:FF:FF) zawierającą zapytanie ARP: „Kto ma adres IP_B? Odpowiedz na adres IP_A oraz MAC_A”. Ramka dociera do wszystkich urządzeń w VLAN-ie.

- **Krok 3 – Przetworzenie i ARP Reply (Unicast):** Wszystkie hosty odbierają ramkę, ale tylko host B rozpoznaje swój adres IP. Host B zapisuje parę (IP_A -\> MAC_A) w swojej tablicy ARP i odsyła bezpośrednią ramkę unicast (Docelowy MAC: MAC_A) z odpowiedzią ARP Reply: „Adres IP_B należy do MAC_B”.

- **Krok 4 – Aktualizacja tablicy ARP i transmisja:** Host A zapisuje parę (IP_B -\> MAC_B) w pamięci podręcznej ARP (wpis jest przechowywany tymczasowo, zwykle od kilkudziesięciu sekund do kilku minut w zależności od systemu operacyjnego) i wysyła właściwe ramki danych.

**IPv6: Neighbor Discovery Protocol (NDP) zamiast ARP:** IPv6 nie używa ARP ani broadcastu w warstwie łącza. NDP (RFC 4861), działający przez ICMPv6, realizuje m.in. wyszukiwanie sąsiadów i routerów, sprawdzanie osiągalności oraz wykrywanie duplikatów adresów (DAD). Neighbor Solicitation (NS, typ 135) zwykle trafia do adresu multicast Solicited-Node (`ff02::1:ffXX:XXXX`), a Neighbor Advertisement (NA, typ 136) zawiera odpowiedź. NDP obejmuje też Router Solicitation/Advertisement; nie jest wyłącznie zamiennikiem ARP.

### Najważniejsze informacje do zapamiętania

- Ramka Ethernet przenosi pakiet w obrębie łącza; router tworzy nową ramkę dla następnego łącza.
- Adres MAC służy do dostarczenia ramki w lokalnym segmencie, a adres IP identyfikuje źródło i cel na poziomie routingu.
- ARP rozwiązuje adres IPv4 na MAC w lokalnym segmencie; IPv6 używa Neighbor Discovery.

### Pytania kontrolne

**1. Co zmienia się, gdy router przekazuje pakiet przez kolejne łącze?**

Odpowiedź: Router usuwa ramkę wejściową i tworzy nową ramkę dla interfejsu wyjściowego, więc adresy MAC zmieniają się na każdym segmencie. Adresy IP zwykle pozostają takie same, z wyjątkiem translacji lub innych funkcji pośrednich.

**2. Dlaczego host wysyła zapytanie ARP o bramę, a nie o zdalny serwer?**

Odpowiedź: Gdy adres serwera leży poza lokalną podsiecią, host przekazuje pakiet do bramy. W ramce Ethernet celem jest MAC bramy, natomiast docelowy adres IP nadal wskazuje serwer.

## Przełączanie (Switching), sieci VLAN i kontrola pętli (STP) <a id="sec-5"></a>

### Zasada działania przełącznika (Switcha) i tablica adresów MAC <a id="sec-5-1"></a>

Hasła: [CAM](#term-cam), [FDB](#term-fdb), [MAC](#term-mac).

Switching (przełączanie) to proces przekazywania ramek w warstwie 2 modelu OSI w oparciu o docelowe adresy MAC. Przełącznik buduje i utrzymuje w pamięci CAM (Content Addressable Memory) tablicę adresów MAC – nazywaną także tablicą CAM lub FDB (Forwarding Database) \[Wykład\].

> [!IMPORTANT]
> **MATERIAŁ DO SAMODZIELNEGO PRZYGOTOWANIA** — przed kolejnymi zajęciami prowadzący prosił o przeczytanie o switchingu, przełączniku i domenie sieciowej. W tym rozdziale wyjaśniono różnicę między przełączaniem, domeną kolizyjną i rozgłoszeniową oraz krok po kroku opisano uczenie, flooding, forwarding i filtering.

**Mechanizm pracy przełącznika:** Cztery podstawowe operacje realizowane przez przełącznik po włączeniu i podczas pracy \[Wykład\]:

- **1. Learning (Uczenie się):** Po odebraniu każdej ramki na danym porcie przełącznik odczytuje jej ŹRÓDŁOWY adres MAC i zapisuje w tablicy MAC powiązanie: (Adres MAC -\> numer portu, numer VLAN, znacznik czasu).

- **2. Flooding (Zalewanie):** Jeśli DOCELOWY adres MAC ramki nie znajduje się jeszcze w tablicy MAC (Unknown Unicast) lub jest adresem rozgłoszeniowym (FF:FF:FF:FF:FF:FF) / grupowym multicast, przełącznik powiela ramkę i wysyła ją na wszystkie aktywne porty należące do tego samego VLAN-u, Z WYJĄTKIEM portu, na którym ramka została odebrana.

- **3. Forwarding (Przekazywanie):** Gdy docelowy adres MAC jest już znany (znajduje się w tablicy MAC), przełącznik kieruje ramkę wyłącznie na ten jeden konkretny port docelowy.

- **4. Filtering (Filtrowanie):** Jeżeli z tablicy MAC wynika, że adres docelowy znajduje się na tym samym porcie, z którego ramka przyszła (np. za pośrednictwem podpiętego huba), przełącznik odrzuca ramkę, nie przesyłając jej dalej.

- **Starzenie wpisów (Aging Time):** Dynamiczne wpisy w tablicy MAC nie są wieczne. Domyślny czas życia nieaktywnego wpisu (aging time) wynosi zazwyczaj 300 sekund (5 minut) \[Wykład\]. Każda kolejna ramka od danego nadawcy zeruje licznik czasu. Po upływie 300 s bez ruchu wpis jest usuwany, aby zwolnić pamięć CAM i umożliwić podłączenie urządzenia do innego portu.

- **Kiedy przełącznik zaczyna zachowywać się jak hub? \[Wykład\]:** Gdy przełącznik nie ma wpisu dla docelowego MAC, zalewa ramkę typu *unknown unicast* w obrębie danego VLAN-u. Przy wyczerpaniu tablicy FDB nowe wpisy mogą nie zostać zapamiętane, przez co taki flooding może się nasilić. Nie oznacza to dosłownie, że urządzenie staje się hubem: ruch nadal nie opuszcza portu wejściowego ani innych VLAN-ów, a w pełnym dupleksie nie powstają kolizje CSMA/CD.

### Domeny kolizyjne i domeny rozgłoszeniowe <a id="sec-5-2"></a>

| **Parametr / Urządzenie**     | **Domena kolizyjna (Collision Domain)**                                                                                                                                          | **Domena rozgłoszeniowa (Broadcast Domain)**                                                                                                        |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Definicja pojęcia**         | Obszar sieci, w którym ramki wysłane jednocześnie przez dwa urządzenia mogą ulec fizycznej kolizji (zderzeniu sygnałów). Wymaga mechanizmu CSMA/CD i pracy w trybie Half-Duplex. | Obszar sieci, do którego dociera ramka rozgłoszeniowa (FF:FF:FF:FF:FF:FF) lub komunikat ARP Request wygenerowany przez dowolny host w tym obszarze. |
| **Koncentrator (Hub – L1)**   | NIE DZIELI – wszystkie porty tworzą jedną wspólną domenę kolizyjną.                                                                                                              | NIE DZIELI – wszystkie porty tworzą jedną domenę rozgłoszeniową.                                                                                    |
| **Przełącznik (Switch – L2)** | DZIELI – każdy pojedynczy port przełącznika stanowi osobną domenę kolizyjną (praca w trybie Full-Duplex bez kolizji).                                                            | NIE DZIELI domyślnie – wszystkie porty tworzą jedną domenę rozgłoszeniową (chyba że skonfigurujemy sieci VLAN).                                     |
| **Router (L3)**               | DZIELI – każdy interfejs routera to osobna domena kolizyjna.                                                                                                                     | DZIELI – routery nie przekazują dalej ruchu broadcast z warstwy 2; każdy interfejs (lub subinterfejs VLAN) to osobna domena rozgłoszeniowa.         |

### Architektura łączenia przełączników w sieci L2 \[Wykład / Tablica\] <a id="sec-5-3"></a>

Podczas wykładu szczegółowo przeanalizowano problem łączenia przełączników w łańcuch (szeregowo: SW1 — SW2 — SW3 — ... — SW50) w porównaniu z architekturą hierarchiczną (gwiazdy / drzewa, gdzie centralny przełącznik agregacyjny/rdzeniowy SW1 łączy się bezpośrednio z przełącznikami dostępowymi SW2, SW3).

- **Topologię hierarchiczną (dostęp–agregacja–rdzeń) łatwiej skalować, monitorować i zabezpieczać niż długi łańcuch.** Łańcuch zwiększa zależność kolejnych urządzeń od pojedynczych łączy i może wydłużyć drogę ramek, ale nie przepełnia sam z siebie tablic MAC: liczba wpisów zależy od liczby aktywnych adresów widzianych przez przełącznik i jego pojemności. Nie ma uniwersalnej normy mówiącej, że wolno łączyć najwyżej 3–5 przełączników. Flooding broadcastów zależy od rozmiaru domeny VLAN i topologii, a nie wyłącznie od liczby urządzeń w łańcuchu.

W praktycznym porządkowaniu sieci warto oddzielać kolejne warstwy decyzji: najpierw fizyczne połączenia i redundancję, potem VLAN-y i domeny rozgłoszeniowe, następnie adresację/bramy L3, a dopiero później routing między sieciami oraz usługi. Przełączniki access obsługują porty końcowe; agregacja zbiera uplinki z wielu szaf lub pomieszczeń; rdzeń zapewnia połączenie między większymi częściami sieci. W małej sieci funkcje agregacji i rdzenia mogą być w jednym urządzeniu. Łańcuch nie jest zawsze zakazany, ale jego awarie i kolejne zależności trzeba uwzględnić w projekcie.

**Diagram 5.3-B — Hierarchia przełączników dostępowych, agregacyjnych i rdzeniowych.** <a id="fig-diagram-5-3-b-hierarchia-prze-cznik-w-dost-powych-agregacyjnych-i-rdzeniowych"></a>

```mermaid
flowchart TD
  C["Rdzeń<br/>połączenie głównych części sieci"] --> A1["Agregacja A"]
  C --> A2["Agregacja B"]
  A1 --> S1["Switch access · szafa 1"]
  A1 --> S2["Switch access · szafa 2"]
  A2 --> S3["Switch access · szafa 3"]
  S1 --> H1["Hosty · access VLAN 10"]
  S2 --> H2["Hosty · access VLAN 20"]
  S3 --> H3["Hosty · access VLAN 30"]
```

Diagram przedstawia wzorzec logiczny, nie obowiązkowy układ każdego kampusu. Porty trunk między przełącznikami muszą przenosić uzgodnione VLAN-y; redundantne połączenia L2 wymagają zapobiegania pętlom (np. STP) albo projektu routowanego. Praktyczna kolejność budowy i sprawdzania sieci:

1. **L1:** sprawdź zasilanie, link, medium i uzgodnioną prędkość/dupleks.
2. **L2:** sprawdź port access, VLAN, tagowanie trunku, tablicę MAC i brak pętli.
3. **L3:** przypisz niepokrywające się podsieci i bramy; sprawdź ARP/NDP.
4. **Routing:** dodaj lub zweryfikuj trasę do celu oraz drogę powrotną.
5. **Usługa:** sprawdź port aplikacji, DNS, firewall i monitoring.

Zmiana infrastruktury produkcyjnej wymaga planu, okna serwisowego, testów po zmianie i procedury cofnięcia — szczegóły procedury opisano w [rozdziale o operacjach NOC](#sec-11-4).

#### Agregacja łączy (LAG i LACP) <a id="sec-5-3-1"></a>

**LAG** (*Link Aggregation Group*) łączy kilka fizycznych łączy Ethernet w jedno logiczne łącze. IEEE 802.1AX opisuje tę funkcję; **LACP** (*Link Aggregation Control Protocol*) pozwala sąsiadującym urządzeniom uzgadniać członkostwo łączy w grupie. Typowe cele to zwiększenie łącznej przepustowości dla wielu przepływów i zachowanie łączności po awarii jednego członka. Oba końce muszą mieć zgodną konfigurację, a dokładne wymagania zależą od sprzętu.

| Co daje LAG                  | Jak działa                                                                                             | Ograniczenie, o którym warto pamiętać                                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Większa łączna przepustowość | Ruch wielu przepływów jest rozdzielany między aktywne łącza, zwykle na podstawie skrótu z pól pakietu. | Pojedynczy przepływ zazwyczaj pozostaje na jednym łączu; nie uzyskuje automatycznie sumy przepustowości całej grupy.     |
| Odporność na awarię łącza    | Po wykryciu awarii ruch może być przeniesiony na pozostałe aktywne łącza grupy.                        | Przepustowość grupy maleje; LAG nie chroni przed awarią wspólnego przełącznika ani wszystkich wspólnych elementów trasy. |
| Jedno logiczne połączenie    | Urządzenia widzą grupę jako jeden interfejs logiczny, np. na łączu przełącznik–przełącznik.            | Prędkości, tryb, VLAN-y i pozostałe parametry członków muszą być zgodne z wymaganiami urządzeń po obu stronach.          |

**Diagram 5.3-A — Agregacja łączy i rozkład przepustowości.** <a id="fig-diagram-5-3-a-agregacja-czy-i-rozk-ad-przepustowo-ci"></a>

```mermaid
flowchart LR
  H["Host / port dostępowy<br/>100 Mb/s"] --> ASW["Switch dostępowy"]
  ASW ==>|"LAG: np. 2 × 400 Gb/s"| AGG["Switch agregacyjny"]
  AGG --> CORE["Rdzeń sieci"]
```

Przykład z wykładu: uplink agregacyjny może składać się z dwóch łączy po 400 Gb/s, ale komputer podłączony przez port 100 Mb/s nadal ogranicza własną komunikację do możliwości tego portu. LAG zwiększa pojemność wspólnego uplinku dla wielu urządzeń i przepływów; nie przyspiesza wolniejszego portu końcowego ani pojedynczego przepływu ponad możliwości jego ścieżki.

### Sieci wirtualne VLAN (IEEE 802.1Q) \[Wykład / Tablica\] <a id="sec-5-4"></a>

Hasło: [VLAN](#term-vlan); kolejność pola VLAN w ramce pokazuje [diagram 802.1Q](#sec-4-1-2).

VLAN (Virtual Local Area Network, standard IEEE 802.1Q) to mechanizm logicznego podziału fizycznej infrastruktury warstwy 2 (jednego lub wielu przełączników) na odizolowane od siebie sieci wirtualne. Każdy VLAN stanowi odrębną domenę rozgłoszeniową. Hosty podpięte do tego samego przełącznika fizycznego, ale przypisane do różnych VLAN-ów, nie widzą się w warstwie 2 i nie mogą się bezpośrednio komunikować bez udziału urządzenia warstwy 3 (routera lub switcha L3).

| **Tryb pracy portu**         | **Przenoszone VLAN-y**                                                     | **Format ramek na kablu**                                                                          | **Typowe zastosowanie**                                                                                                                                        |
| ---------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Access (Port dostępowy)**  | Dokładnie jeden przypisany VLAN (np. VLAN 100).                            | Ramki NIETAGOWANE (standardowy Ethernet II, 64–1518 B).                                            | Podłączanie urządzeń końcowych (komputery PC, drukarki, kamery IP, serwery bez wirtualizacji).                                                                 |
| **Trunk (Łącze agregujące)** | Wiele sieci VLAN jednocześnie (lista dopuszczonych VLAN-ów, np. 100, 101). | Ramki TAGOWANE nagłówkiem IEEE 802.1Q (68–1522 B, EtherType 0x8100), z wyjątkiem VLAN-u natywnego. | Połączenia między przełącznikami (Switch–Switch), między przełącznikiem a routerem (Router-on-a-Stick) oraz do serwerów z hiperwizorem (VMware ESXi, Proxmox). |
| **Hybrid (Hybrydowy)**       | Jeden lub wiele VLAN-ów (konfigurowane per VLAN jako tagged lub untagged). | Mieszane (część VLAN-ów z tagiem 802.1Q, część bez tagu).                                          | Tryb specyficzny dla wybranych producentów (np. Huawei, HP/Aruba); w standardowej praktyce zastępowany przez jawne porty Access i Trunk \[Wykład\].            |

- **QinQ / VLAN stacking (IEEE 802.1ad, Provider Bridging):** W typowym wariancie dostawca dodaje zewnętrzny tag usługi S-tag do ramki klienta, która może już zawierać wewnętrzny C-tag 802.1Q. Sieć operatora przekazuje ruch według S-tag, zachowując VLAN klienta w środku. Typowe TPID to `0x88A8` dla zewnętrznego S-tag i `0x8100` dla wewnętrznego C-tag; urządzenia mogą obsługiwać także inne wartości, dlatego końce łącza muszą mieć zgodną konfigurację. Dwa tagi dodają łącznie 8 B narzutu względem ramki nietagowanej, więc ścieżka musi obsłużyć większą ramkę. QinQ pozwala operatorowi przenosić wiele sieci klientów, również gdy używają tych samych numerów VLAN; samo tagowanie nie wykonuje routingu IP \[Cisco: konfiguracja QinQ\](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/layer2-tunnels/layer2-tunnels-configuration-guide/c-configure-qinq.html).

- **Liczba dostępnych sieci VLAN:** Pole VLAN ID (VID) w nagłówku IEEE 802.1Q ma długość 12 bitów, co daje 2^12 = 4096 możliwych wartości (0–4095). Wartości 0 (oznacza ramkę priorytetową bez przypisanego VLAN-u) oraz 4095 (zarezerwowana przez standard) nie mogą być użyte do adresacji sieci. Zatem użytecznych sieci VLAN jest dokładnie 4094 (numery od 1 do 4094) \[Wykład\].

- **VLAN natywny (Native VLAN) i rola VLAN 1:** VLAN natywny to jedyny VLAN na porcie Trunk, którego ramki są przesyłane bez tagu 802.1Q (w celu zapewnienia kompatybilności wstecznej z urządzeniami nieobsługującymi tagowania). VLAN natywny jest na typowych trunkach VLAN-em przenoszonym bez tagu, ale szczegóły zależą od producenta i konfiguracji. VLAN 1 jest domyślny w wielu konfiguracjach, szczególnie Cisco, lecz nie należy traktować go jako uniwersalnej cechy każdego urządzenia. Niektóre protokoły kontrolne używają VLAN 1 w implementacjach konkretnego producenta. W sieci produkcyjnej należy jawnie uzgodnić native VLAN po obu stronach i ograniczyć VLAN-y dopuszczone na trunku; często wybiera się nieużywany VLAN natywny.

- **Tagowanie 802.1Q na komputerach PC i serwerach \[Wykład\]:** Jeżeli host końcowy zostanie podłączony do portu Trunk, jego karta sieciowa (NIC) musi mieć skonfigurowaną obsługę standardu 802.1Q (utworzony subinterfejs VLAN), w przeciwnym razie odrzuci ramki z polem EtherType 0x8100. W systemie Linux realizuje się to poleceniem: ip link add link eth0 name eth0.100 type vlan id 100, natomiast w systemach Windows/Windows Server wymaga to wsparcia sterownika karty sieciowej lub konfiguracji przełącznika wirtualnego Hyper-V.

### Pętle w warstwie 2 i protokoły z rodziny STP (Spanning Tree Protocol) <a id="sec-5-5"></a>

Nadmiarowe łącza L2 bez mechanizmu kontroli pętli mogą utworzyć pętlę. Ramka Ethernet nie ma pola TTL, więc broadcasty, nieznane unicasty i część ruchu multicast mogą krążyć i być powielane, wywołując burzę rozgłoszeniową oraz niestabilność tablic MAC.

- **Możliwe skutki pętli w warstwie 2:** (1) burza rozgłoszeniowa zużywająca znaczną część przepustowości i zasobów urządzeń; (2) niestabilność tablic MAC (*MAC flapping*), gdy ten sam adres źródłowy pojawia się na różnych portach; (3) utrata łączności w dotkniętej domenie. Skala i tempo awarii zależą od topologii oraz ruchu.

Rozwiązaniem tego problemu są protokoły drzewa rozpinającego (Spanning Tree), które logicznie blokują nadmiarowe ścieżki (port pozostaje fizycznie aktywny w L1, ale nie przekazuje ramek użytkowników w L2), tworząc topologię drzewa bez pętli. Po awarii aktywnej ścieżki protokół może ponownie przeliczyć topologię i odblokować łącze zapasowe.

**Diagram 5.5-A — Usuwanie pętli przez drzewo rozpinające.** <a id="fig-diagram-5-5-a-usuwanie-p-tli-przez-drzewo-rozpinaj-ce"></a>

```mermaid
flowchart LR
  SW1["SW1 · root bridge"] --- SW2[SW2]
  SW1 --- SW3[SW3]
  SW2 ---|"ścieżka zapasowa: port w discarding"| SW3
```

STP/RSTP pozostawia fizyczne łącze, ale blokuje przekazywanie ramek użytkowników na wybranym porcie, aby usunąć pętlę logiczną.

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Protokół</strong></th>
<th><strong>Standard / Producent</strong></th>
<th><strong>Czas konwergencji (przełączenia)</strong></th>
<th><strong>Charakterystyka techniczna</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>STP<br />
(Spanning Tree Protocol)</strong></td>
<td>IEEE 802.1D<br />
(autorka: Radia Perlman)</td>
<td>zależny od timerów, topologii i urządzeń<br />
(klasyczne STP może konwergować długo)</td>
<td>Klasyczny protokół tworzący wspólne drzewo rozpinające (CST). W wielu współczesnych sieciach stosuje się RSTP lub MSTP; STP pozostaje istotne przy starszych urządzeniach i konfiguracjach.</td>
</tr>
<tr class="even">
<td><strong>RSTP<br />
(Rapid STP)</strong></td>
<td>IEEE 802.1w<br />
(włączony do 802.1D-2004)</td>
<td>brak stałej gwarantowanej wartości<br />
(RSTP zwykle konwerguje szybciej niż klasyczne STP)</td>
<td>Szybki protokół drzewa rozpinającego; redukuje liczbę stanów portu do 3 (Discarding, Learning, Forwarding) i wykorzystuje aktywny mechanizm uzgadniania (Proposal/Agreement). Najczęściej stosowany w praktyce [Wykład].</td>
</tr>
<tr class="odd">
<td><strong>MSTP<br />
(Multiple STP)</strong></td>
<td>IEEE 802.1s<br />
(włączony do 802.1Q)</td>
<td>zależny od topologii i implementacji</td>
<td>Umożliwia grupowanie wielu sieci VLAN w kilka niezależnych instancji drzewa rozpinającego (MSTI), pozwalając na równoważenie obciążenia na łączach redundantnych bez tworzenia osobnego drzewa dla każdego z tysięcy VLAN-ów.</td>
</tr>
<tr class="even">
<td><strong>VSTP / PVST+</strong></td>
<td>VSTP: Juniper<br />
PVST+: Cisco</td>
<td>zależny od topologii i implementacji<br />
(RPVST+ to wariant Cisco)</td>
<td>Rozwiązania umożliwiające uruchomienie osobnej instancji drzewa rozpinającego dla każdego pojedynczego VLAN-u (per-VLAN), co pozwala wybierać różne przełączniki główne (Root Bridge) dla różnych VLAN-ów [Wykład].</td>
</tr>
</tbody>
</table>

**Zasada działania protokołu STP:** Algorytm działania STP / RSTP krok po kroku \[Wykład\]:

- **1. Wybór przełącznika głównego (Root Bridge):** Przełączniki wymieniają ramki kontrolne BPDU (Bridge Protocol Data Units, docelowy MAC multicast 01:80:C2:00:00:00). Root Bridge zostaje przełącznik o najniższym Bridge ID. W klasycznym ujęciu obejmuje ono priorytet, rozszerzenie identyfikatora systemowego (np. VLAN ID w wariantach per-VLAN) oraz adres MAC. Niższa wartość wygrywa; priorytet i sposób kodowania zależą od wersji standardu i implementacji. W sieciach produkcyjnych administrator zawsze wymusza wybór Root Bridge ręcznie na głównym przełączniku agregacyjnym (ustawiając niski priorytet, np. 4096 lub 0), aby przypadkowy stary switch na brzegu sieci nie przejął roli korzenia \[Wykład\].

- **2. Wybór ścieżek o najniższym koszcie (Root Path Cost):** Każdy przełącznik poza Root Bridge wyznacza dokładnie jeden Port Główny (Root Port – RP) prowadzący najtańszą ścieżką do Root Bridge. Koszt portu zależy od przepustowości według algorytmu i skali, które obsługuje urządzenie. W popularnej długiej skali przykładowe koszty to 10 Mb/s = 2 000 000, 100 Mb/s = 200 000, 1 Gb/s = 20 000, 10 Gb/s = 2 000. Trzeba sprawdzić używaną skalę; nie jest to uniwersalna wartość skonfigurowana identycznie na wszystkich urządzeniach. Koszty portów sumują się wzdłuż ścieżki do Root Bridge \[Wykład – korekta potwierdzona na wykładzie\].

- **3. Wybór portów desygnowanych i blokowanie pętli:** Na każdym segmencie łączącym dwa przełączniki port o niższym koszcie do korzenia staje się Portem Desygnowanym (Designated Port – DP, stan Forwarding), natomiast port po przeciwnej stronie łącza zapasowego zostaje przełączony w stan Discarding/Blocking (zatrzymuje ruch użytkowników, nasłuchując jedynie ramek BPDU).

- **4. Porty brzegowe (Edge Ports / PortFast):** Porty dostępowe (Access), do których podłączone są wyłącznie komputery końcowe (a nie inne przełączniki), konfiguruje się jako porty brzegowe (edge), aby natychmiast przechodziły w stan Forwarding bez opóźnień (zabezpiecza się je mechanizmem BPDU Guard).

### Najważniejsze informacje do zapamiętania

- Przełącznik uczy się adresów MAC ze źródłowych ramek i przekazuje znane unicastowe ramki do właściwego portu.
- VLAN oddziela domeny rozgłoszeniowe; wspólny numer VLAN na dwóch przełącznikach nie dowodzi istnienia wspólnej domeny bez łączności L2.
- STP zapobiega pętlom L2, blokując wybrane redundantne ścieżki, które mogą zostać uruchomione po zmianie topologii.

### Pytania kontrolne

**1. Co zrobi switch, gdy nie zna docelowego MAC w danym VLAN-ie?**

Odpowiedź: Zaleje ramkę na pozostałe porty należące do tego samego VLAN-u, z wyjątkiem portu wejściowego. Nadal respektuje granice VLAN i nie staje się przez to dosłownie hubem.

**2. Po co konfiguruje się trunk 802.1Q?**

Odpowiedź: Trunk przenosi ruch wielu VLAN-ów przez jedno łącze między urządzeniami. Tag 802.1Q identyfikuje VLAN ramki; sposób obsługi ruchu natywnego i dozwolonych VLAN-ów trzeba ustawić zgodnie z konfiguracją urządzeń.

## Warstwa sieciowa: adresowanie IPv4, podsieci (CIDR/VLSM) i IPv6 <a id="sec-6"></a>

### Budowa adresu IPv4 i klasy historyczne <a id="sec-6-1"></a>

Adres IPv4 ma długość 32 bitów (4 bajty) i zapisywany jest w notacji dziesiętnej z kropkami (dotted-decimal), jako cztery oktety z zakresu 0–255 (np. 192.168.10.25). Składa się z dwóch części rozdzielonych maską podsieci: części sieciowej (identyfikującej sieć) oraz części hosta (identyfikującej konkretny interfejs w tej sieci).

| **Klasa**   | **Zakres 1. oktetu** | **Wiodące bity** | **Domyślna maska**  | **Przeznaczenie i status**                                                                                                                                        |
| ----------- | -------------------- | ---------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Klasa A** | 1 – 126              | 0xxxxxxx         | 255.0.0.0 (/8)      | Bardzo duże sieci (16 777 214 hostów). Oktet 0 (sieć bieżąca) i 127 (loopback) zarezerwowane. Podział klasowy jest historyczny (zastąpiony przez CIDR w 1993 r.). |
| **Klasa B** | 128 – 191            | 10xxxxxx         | 255.255.0.0 (/16)   | Średnie i duże sieci (65 534 hostów). Status: historyczny.                                                                                                        |
| **Klasa C** | 192 – 223            | 110xxxxx         | 255.255.255.0 (/24) | Małe sieci lokalne (254 hostów). Status: historyczny.                                                                                                             |
| **Klasa D** | 224 – 239            | 1110xxxx         | Brak (nie dotyczy)  | Adresacja grupowa Multicast (224.0.0.0/4) – aktualnie używana.                                                                                                    |
| **Klasa E** | 240 – 255            | 1111xxxx         | Brak (nie dotyczy)  | Zarezerwowana do celów badawczych i eksperymentalnych (240.0.0.0/4).                                                                                              |

### Specjalne i zarezerwowane zakresy adresów IPv4 <a id="sec-6-2"></a>

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Zakres adresów (CIDR)</strong></th>
<th><strong>Dokument RFC</strong></th>
<th><strong>Nazwa i zastosowanie techniczne</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>10.0.0.0/8 (10.0.0.0 – 10.255.255.255)<br />
172.16.0.0/12 (172.16.0.0 – 172.31.255.255)<br />
192.168.0.0/16 (192.168.0.0 – 192.168.255.255)</strong></td>
<td>RFC 1918</td>
<td>Adresy prywatne (Private IPv4), nieprzeznaczone do globalnego routingu. Przy dostępie do publicznego Internetu zwykle stosuje się translację NAT/PAT albo proxy; NAT nie jest jednak właściwością wymaganą przez sam IPv4 ani zabezpieczeniem samym w sobie.</td>
</tr>
<tr class="even">
<td><strong>127.0.0.0/8 (najczęściej 127.0.0.1)</strong></td>
<td>RFC 1122</td>
<td>Pętla zwrotna (Loopback / localhost). Ruch skierowany na ten zakres nie opuszcza stosu sieciowego systemu operacyjnego; służy do testów lokalnych usług.</td>
</tr>
<tr class="odd">
<td><strong>169.254.0.0/16 (169.254.1.0 – 169.254.254.255)</strong></td>
<td>RFC 3927</td>
<td>Link-Local / APIPA (Automatic Private IP Addressing). Adres nadawany automatycznie przez system operacyjny, gdy host jest skonfigurowany na DHCP, ale serwer DHCP nie odpowiada.</td>
</tr>
<tr class="even">
<td><strong>100.64.0.0/10 (100.64.0.0 – 100.127.255.255)</strong></td>
<td>RFC 6598</td>
<td>Shared Address Space (CGNAT – Carrier-Grade NAT). Pula używana przez operatorów ISP po stronie sieci dostępowej do translacji ruchu abonentów.</td>
</tr>
<tr class="odd">
<td><strong>224.0.0.0/4 (224.0.0.0 – 239.255.255.255)</strong></td>
<td>RFC 5771</td>
<td>Adresacja Multicast (np. 224.0.0.1 – wszystkie hosty, 224.0.0.2 – wszystkie routery, 224.0.0.5/6 – OSPF).</td>
</tr>
<tr class="even">
<td><strong>255.255.255.255/32</strong></td>
<td>RFC 919</td>
<td>Ograniczony adres rozgłoszeniowy (Limited Broadcast) – dociera do wszystkich hostów w lokalnej domenie rozgłoszeniowej; nigdy nie jest przekazywany przez routery.</td>
</tr>
</tbody>
</table>

Adresacja IP ma także różne **typy transmisji**. Zasoby adresowe przydziela się hierarchicznie: globalną pulą koordynuje IANA, a adresy w regionie przydziela RIR — w Europie RIPE NCC — często za pośrednictwem LIR. Zobacz [organizacje i podział ról](#sec-1-3).

#### Unicast IPv4 <a id="sec-6-2-1"></a>

**Unicast** oznacza komunikację od jednego nadawcy do jednego odbiorcy. Większość zwykłych połączeń IP jest unicastowa; adres może być prywatny albo publiczny, a jego osiągalność zależy od konfiguracji routingu i filtrów.

#### Broadcast IPv4 <a id="sec-6-2-2"></a>

**Broadcast** oznacza wysłanie pakietu do wszystkich hostów w danej domenie rozgłoszeniowej. IPv4 ma m.in. ograniczony adres rozgłoszeniowy `255.255.255.255`, którego routery nie przekazują dalej; broadcast skierowany do konkretnej podsieci zależy od jej adresacji i nie jest równoważny multicastowi.

#### Multicast IP <a id="sec-6-2-3"></a>

**Multicast** dostarcza ruch do hostów, które dołączyły do grupy. IPv4 używa zakresu `224.0.0.0/4`, a członkostwo hostów sygnalizuje m.in. IGMP; IPv6 używa adresów zaczynających się od `ff00::/8` i mechanizmu MLD opartego na ICMPv6. Multicast nie oznacza rozsyłania do wszystkich hostów, a IPv6 nie ma broadcastu. Zobacz [IGMP](#sec-7-2) i [NDP/Neighbor Discovery](#sec-4-4).

### CIDR, formaty zapisu maski podsieci oraz obliczanie adresów <a id="sec-6-3"></a>

Hasło: [CIDR](#term-cidr).

Wprowadzony w 1993 roku (RFC 1519, obecnie RFC 4632) mechanizm CIDR (Classless Inter-Domain Routing) zniósł sztywny podział na klasy A, B i C, wprowadzając prefiks sieciowy o dowolnej długości /n (od /0 do /32). Maska podsieci musi być zawsze ciągłym blokiem jedynek (część sieciowa) zakończonym ciągłym blokiem zer (część hosta).

| **Format zapisu**             | **Przykład dla sieci /24**          | **Przykład dla sieci /27**          | **Zastosowanie praktyczne**                                                                                                                                   |
| ----------------------------- | ----------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Prefiksowy (CIDR)**         | /24 (np. 192.168.1.0/24)            | /27 (np. 10.10.10.64/27)            | Standardowy zapis w routingu, dokumentacji, poleceniach Linux (ip a).                                                                                         |
| **Dziesiętny kropkowy**       | 255.255.255.0                       | 255.255.255.224                     | Konfiguracja interfejsów w systemach Windows, Cisco IOS, plikach konfiguracyjnych.                                                                            |
| **Binarny**                   | 11111111.11111111.11111111.00000000 | 11111111.11111111.11111111.11100000 | Analiza operacji logicznej AND (Adres IP AND Maska = Adres sieci).                                                                                            |
| **Maska odwrotna (Wildcard)** | 0.0.0.255                           | 0.0.0.31                            | Odwrotność maski (255 − oktet maski); stosowana w listach kontroli dostępu (ACL) oraz konfiguracji protokołu OSPF (np. network 192.168.1.0 0.0.0.255 area 0). |

**Klasyczne granice a CIDR.** Historyczne klasy używały domyślnych granic `/8`, `/16` i `/24`. CIDR pozwala wybrać granicę prefiksu niezależnie od pierwszego oktetu, dzięki czemu można dopasować rozmiar podsieci do potrzeb i agregować sąsiednie bloki. Współczesny routing opiera się na prefiksach CIDR, a podział klasowy jest pojęciem historycznym.

| Podejście            | Przykładowa granica                   | Skutek projektowy                                                                          |
| -------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------ |
| Klasowe, historyczne | adresy klasy A `/8`, B `/16`, C `/24` | Duże, sztywne pule; trudne dopasowanie rozmiaru do liczby hostów                           |
| CIDR, bezklasowe     | np. `10.10.10.64/27`                  | Dowolna długość prefiksu; bloki można dzielić i agregować przy zachowaniu granic binarnych |

**Wzory obliczeniowe:** Jeżeli maska ma długość /n, to liczba bitów przeznaczonych na adresację hostów wynosi h = 32 − n. Całkowita liczba adresów w podsieci wynosi 2^h, natomiast liczba użytecznych adresów dla hostów wynosi 2^h − 2 (odejmujemy dwa adresy zarezerwowane: pierwszy adres w bloku – wszystkie bity hosta równe 0 – to Adres Sieci, a ostatni adres w bloku – wszystkie bity hosta równe 1 – to Adres Rozgłoszeniowy / Broadcast). Wyjątki: maska /31 (RFC 3021 – 2 adresy użyteczne na łączach punkt–punkt między routerami) oraz /32 (pojedynczy adres hosta).

| **Prefiks CIDR** | **Maska dziesiętna** | **Maska Wildcard** | **Bity hosta (h)** | **Wszystkie adresy (2^h)** | **Użyteczne hosty (2^h − 2)** |
| ---------------- | -------------------- | ------------------ | ------------------ | -------------------------- | ----------------------------- |
| **/24**          | 255.255.255.0        | 0.0.0.255          | 8                  | 256                        | 254                           |
| **/25**          | 255.255.255.128      | 0.0.0.127          | 7                  | 128                        | 126                           |
| **/26**          | 255.255.255.192      | 0.0.0.63           | 6                  | 64                         | 62                            |
| **/27**          | 255.255.255.224      | 0.0.0.31           | 5                  | 32                         | 30                            |
| **/28**          | 255.255.255.240      | 0.0.0.15           | 4                  | 16                         | 14                            |
| **/29**          | 255.255.255.248      | 0.0.0.7            | 3                  | 8                          | 6                             |
| **/30**          | 255.255.255.252      | 0.0.0.3            | 2                  | 4                          | 2 (łącza P2P)                 |
| **/31**          | 255.255.255.254      | 0.0.0.1            | 1                  | 2                          | 2 (RFC 3021 P2P)              |
| **/32**          | 255.255.255.255      | 0.0.0.0            | 0                  | 1                          | 1 (trasa hosta)               |

#### Szybka metoda rozmiaru bloku (Magic Number)

Dla maski z niepełnym oktetem znajdź oktet maski o wartości od 1 do 254. Rozmiar bloku w tym oktecie wynosi `256 − wartość maski`. Dalsze oktety adresu sieci ustaw na 0, a dalsze oktety broadcastu na 255. Jeśli prefiks kończy się na granicy oktetu, odczytaj sieć i broadcast bezpośrednio z maski.

1. Oblicz rozmiar bloku.
2. W oktecie adresu IP odpowiadającym niepełnemu oktetowi maski znajdź największą wielokrotność bloku, która nie przekracza wartości tego oktetu. To początek podsieci.
3. Dodaj blok i odejmij 1, aby otrzymać broadcast w tym oktecie.
4. W typowych podsieciach IPv4 od `/1` do `/30` adresy hostów zaczynają się od sieć + 1 i kończą na broadcast − 1. Prefiks `/0` jest trasą domyślną, a `/31` i `/32` mają szczególne zastosowania.

**Przykład: adres `10.10.10.77/27`**

| Krok             | Obliczenie                                         | Wynik                       |
| ---------------- | -------------------------------------------------- | --------------------------- |
| Maska            | `/27 = 255.255.255.224`                            | Niepełny jest czwarty oktet |
| Rozmiar bloku    | `256 − 224`                                        | `32`                        |
| Początek zakresu | Największa wielokrotność 32 nie większa niż 77     | `64`                        |
| Sieć             | Zachowaj pierwsze trzy oktety, czwarty ustaw na 64 | `10.10.10.64/27`            |
| Broadcast        | `64 + 32 − 1`                                      | `10.10.10.95`               |
| Hosty            | `10.10.10.65` do `10.10.10.94`                     | 30 adresów użytecznych      |

**Obliczenie bitowe tego samego przykładu.** `/27` oznacza, że 27 pierwszych bitów jest prefiksem sieci, a 5 ostatnich — częścią hosta. W ostatnim oktecie `77` zapisuje się jako `01001101`, a maskę `224` jako `11100000`. Operacja AND zachowuje tylko bity sieci: `01001101 AND 11100000 = 01000000`, czyli `64`. Stąd identyfikatorem sieci jest `10.10.10.64/27`. Pięć bitów hosta daje `2⁵ = 32` adresy: sieć `.64`, hosty `.65–.94`, broadcast `.95`.

| Adres/prefiks    | Ostatni oktet (binarnie) | Wynik / znaczenie                   |
| ---------------- | ------------------------ | ----------------------------------- |
| IP `10.10.10.77` | `01001101`               | Adres wejściowy                     |
| Maska `/27`      | `11100000` (`224`)       | 3 bity sieci w tym oktecie, 5 hosta |
| IP AND maska     | `01000000` (`64`)        | Początek bloku, adres sieci         |
| Broadcast        | `01011111` (`95`)        | Ostatni adres w 32-adresowym bloku  |

**Diagram 6.3-A — Podział puli `/24` na coraz mniejsze prefiksy CIDR.** <a id="fig-diagram-6-3-a-podzia-puli-24-na-coraz-mniejsze-prefiksy-cidr"></a>

```mermaid
flowchart LR
  P24["10.10.10.0/24<br/>256 adresów"] --> P25a["10.10.10.0/25<br/>.0–.127"]
  P24 --> P25b["10.10.10.128/25<br/>.128–.255"]
  P25a --> P26a["10.10.10.0/26<br/>.0–.63"]
  P25a --> P26b["10.10.10.64/26<br/>.64–.127"]
  P26b --> P27a["10.10.10.64/27<br/>.64–.95"]
  P26b --> P27b["10.10.10.96/27<br/>.96–.127"]
```

**Interpretacja Diagramu 6.3-A — podział bezklasowej puli `/24`.** <a id="fig-rysunek-6-3-a-podzia-bezklasowej-puli-24"></a> Każde wydłużenie prefiksu o jeden bit dzieli blok na dwie równe połowy. Przykład IP `.77/27` trafia do gałęzi `.64–.95`, a nie do `.96–.127`. Prefiksy `/25`, `/26` i `/27` nie są „klasami” — to dowolne długości maski CIDR.

**CIDR w routingu (agregacja).** Mechanizm działa też w drugą stronę: kilka sąsiadujących bloków można przedstawić krótszym, wspólnym prefiksem, jeśli ich zakresy są wyrównane i polityka ogłaszania na to pozwala. Na przykład `192.0.2.0/25` i `192.0.2.128/25` dokładnie pokrywają `192.0.2.0/24`. Nie wolno agregować dowolnych sieci tylko dlatego, że mają podobne początki — agregat musi obejmować właściwy zakres i nie może kierować ruchu do nieosiągalnych adresów.

| Podział adresu `10.10.10.77` | Prefix/maska      | Rozmiar bloku | Zakres bloku | Czy obejmuje `.77`? |
| ---------------------------- | -----------------:| -------------:| ------------ | ------------------- |
| `/24`                        | `255.255.255.0`   | 256           | `.0–.255`    | Tak                 |
| `/25`                        | `255.255.255.128` | 128           | `.0–.127`    | Tak                 |
| `/26`                        | `255.255.255.192` | 64            | `.64–.127`   | Tak                 |
| `/27`                        | `255.255.255.224` | 32            | `.64–.95`    | Tak                 |
| `/28`                        | `255.255.255.240` | 16            | `.64–.79`    | Tak                 |
| `/29`                        | `255.255.255.248` | 8             | `.72–.79`    | Tak                 |
| `/30`                        | `255.255.255.252` | 4             | `.76–.79`    | Tak                 |

Ta sama liczba IP może więc należeć do wielu nakładających się bloków. W konfiguracji hosta i tablicy tras liczy się konkretny prefiks; do routingu wybiera się najdokładniejszy pasujący blok.

### Podział na podsieci o zmiennej długości maski (VLSM) <a id="sec-6-4"></a>

VLSM (Variable Length Subnet Mask) to technika podziału sieci głównej na podsieci o różnej wielkości, dopasowane do rzeczywistego zapotrzebowania na adresy hostów (co zapobiega marnowaniu adresów IP). Złota zasada projektowania VLSM: podział zawsze rozpoczynamy od podsieci wymagającej największej liczby adresów, przydzielając kolejne bloki od początku puli.

**Przykład praktyczny VLSM:** Zadanie: Podziel pulę 192.168.10.0/24 dla trzech działów: Dział A (100 hostów), Dział B (50 hostów), Dział C (20 hostów) oraz łącza router–router (2 hosty).

- **1. Dział A (100 hostów):** Najmniejsza potęga dwójki \>= 100 + 2 to 128 (2^7 -\> h=7 -\> maska /25). Sieć: 192.168.10.0/25 (hosty .1 – .126, broadcast .127).

- **2. Dział B (50 hostów):** Najmniejsza potęga dwójki \>= 50 + 2 to 64 (2^6 -\> h=6 -\> maska /26). Sieć: 192.168.10.128/26 (hosty .129 – .190, broadcast .191).

- **3. Dział C (20 hostów):** Najmniejsza potęga dwójki \>= 20 + 2 to 32 (2^5 -\> h=5 -\> maska /27). Sieć: 192.168.10.192/27 (hosty .193 – .222, broadcast .223).

- **4. Łącze P2P (2 hosty):** Najmniejsza potęga dwójki \>= 2 + 2 to 4 (2^2 -\> h=2 -\> maska /30). Sieć: 192.168.10.224/30 (hosty .225 – .226, broadcast .227). Pozostały zakres .228 – .255 pozostaje jako rezerwa.

**Diagram 6.4-A — Przydział podsieci VLSM od największego bloku.** <a id="fig-diagram-6-4-a-przydzia-podsieci-vlsm-od-najwi-kszego-bloku"></a>

```mermaid
flowchart TD
  ROOT["Pula 192.168.10.0/24"] --> A["Dział A · 100 hostów<br/>192.168.10.0/25"]
  ROOT --> REST["Pozostała pula .128–.255"]
  REST --> B["Dział B · 50 hostów<br/>192.168.10.128/26"]
  REST --> REST2["Pozostała pula .192–.255"]
  REST2 --> C["Dział C · 20 hostów<br/>192.168.10.192/27"]
  REST2 --> REST3["Pozostała pula .224–.255"]
  REST3 --> P2P["Łącze P2P<br/>192.168.10.224/30"]
  REST3 --> RES["Rezerwa<br/>.228–.255"]
```

**Interpretacja Diagramu 6.4-A — przydział VLSM od największego bloku do najmniejszego.** <a id="fig-rysunek-6-4-a-przydzia-vlsm-od-najwi-kszego-bloku-do-najmniejszego"></a> Najpierw przydziela się `/25` dla 100 hostów, następnie w pozostałej przestrzeni `/26`, `/27` i `/30`. Każdy blok zaczyna się na granicy wyrównanej do swojego rozmiaru: 128, 64, 32 i 4 adresów. W ten sposób bloki się nie nakładają, a końcowa pula `.228–.255` zostaje wolna na rozwój.

### Protokół IPv6 (Internet Protocol version 6) <a id="sec-6-5"></a>

IPv6 (RFC 8200) zapewnia większą przestrzeń adresową i zmieniony format nagłówka IP. Nie jest zgodny bitowo z IPv4; do komunikacji między rodzinami adresów potrzebne są mechanizmy przejściowe, np. dual stack albo DNS64/NAT64. IPv6 nie oznacza, że każdy adres hosta jest publicznie routowalny: obok GUA używa się m.in. adresów link-local i ULA. Adres IPv6 ma długość 128 bitów i zapisywany jest jako 8 grup po 4 cyfry szesnastkowe oddzielone dwukropkami (np. 2001:0db8:0000:0000:0000:0000:0000:0001). Zasady skracania zapisu: (1) w każdej grupie można pominąć wiodące zera (0db8 -\> db8); (2) jeden najdłuższy ciąg samych zerowych grup można zastąpić podwójnym dwukropkiem :: (tylko raz w jednym adresie!). Powyższy adres skraca się do postaci: 2001:db8::1.

- **Kluczowe cechy architektoniczne IPv6:** Stały rozmiar podstawowego nagłówka (40 bajtów, bez sumy kontrolnej), brak fragmentacji przez routery pośrednie (fragmentować może host nadawczy, m.in. po Path MTU Discovery), brak broadcastu IPv6 i brak ARP (NDP korzysta m.in. z multicastu), a typowy prefiks podsieci LAN to `/64` (64 bity prefiksu i 64 bity identyfikatora interfejsu).

| **Prefiks / Adres IPv6**       | **Typ adresu IPv6**          | **Odpowiednik w IPv4 (jeśli istnieje) i przeznaczenie \[Wykład\]**                                                                                                                                                                                |
| ------------------------------ | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **2000::/3**                   | Global Unicast Address (GUA) | Globalne adresy IPv6 unicast. Przydzielone adresy mogą być routowane w publicznym Internecie; sam prefiks nie gwarantuje, że konkretny adres został przydzielony ani jest osiągalny.                                                              |
| **fe80::/10**                  | Link-Local Address           | Adresy ważne tylko na lokalnym łączu i nieprzekazywane przez routery. Tworzone na interfejsach IPv6; używane m.in. przez NDP oraz jako adres źródłowy Router Advertisement. Nie są odpowiednikiem zakresu IPv4 `169.254.0.0/16`.                  |
| **fc00::/7 (zwykle fd00::/8)** | Unique Local Address (ULA)   | Adresacja do komunikacji lokalnej, nieprzeznaczona do routingu w publicznym Internecie. `fc00::/7` jest zarezerwowane dla ULA; lokalne przydziały używają `fd00::/8`. To funkcjonalna analogia do prywatnych IPv4, ale nie odpowiednik bit w bit. |
| **::1/128**                    | Loopback                     | 127.0.0.1 – interfejs pętli zwrotnej hosta.                                                                                                                                                                                                       |
| **::/128**                     | Unspecified                  | 0.0.0.0 – adres nieokreślony (używany np. podczas autokonfiguracji przed uzyskaniem adresu).                                                                                                                                                      |
| **ff00::/8**                   | Multicast                    | 224.0.0.0/4. Np. ff02::1 (wszystkie węzły w łączu), ff02::2 (wszystkie routery w łączu).                                                                                                                                                          |
| **Adresacja Anycast**          | Anycast (z puli GUA)         | Ten sam adres IP przypisany jednocześnie do wielu rozproszonych geograficznie serwerów. Protokoły routingu (BGP) kierują pakiet klienta do najbliższego topologicznie węzła (np. serwery Root DNS, CDN).                                          |

#### Global Unicast Address (GUA) <a id="sec-6-5-1"></a>

**GUA** to globalny adres unicast IPv6. Prefiks `2000::/3` obejmuje globalną pulę unicast; rzeczywista osiągalność zależy od przydzielenia adresu i ogłaszania tras. GUA nie oznacza, że zapora hosta ma dopuścić wszystkie połączenia przychodzące.

#### Unique Local Address (ULA) <a id="sec-6-5-2"></a>

**ULA** z `fc00::/7` służy do komunikacji lokalnej i nie jest przeznaczona do routingu w publicznym Internecie. W praktyce lokalne pule tworzy się z `fd00::/8`; to funkcjonalna analogia prywatnych adresów IPv4, ale nie ten sam mechanizm.

#### Link-local <a id="sec-6-5-3"></a>

Adres **link-local** z `fe80::/10` działa wyłącznie w obrębie lokalnego łącza i nie jest przekazywany przez routery. Jest wykorzystywany m.in. przez Neighbor Discovery i komunikaty Router Advertisement.

#### Multicast IPv6 <a id="sec-6-5-4"></a>

Adresy multicast należą do `ff00::/8`. Pozwalają wysłać pakiet do wskazanej grupy odbiorców; IPv6 nie używa broadcastu. Przykładowo `ff02::1` oznacza wszystkie węzły w łączu.

#### Anycast IPv6 <a id="sec-6-5-5"></a>

Anycast przypisuje ten sam adres unicast wielu węzłom. Routing dostarcza pakiet do jednego z nich, zgodnie z trasami i polityką sieci; nie musi to być najbliższy geograficznie serwer. Przykładem są usługi DNS i CDN.

Więcej o autokonfiguracji IPv6 przez SLAAC znajduje się w [sekcji 7.3](#sec-7-3).

W prostej sieci bez relay klient i serwer wymieniają komunikaty bezpośrednio w tym samym segmencie. Odpowiedzi DHCP mogą być broadcast lub unicast zależnie od stanu klienta i flag protokołu.

> [!IMPORTANT]
> **MATERIAŁ DO SAMODZIELNEGO PRZYGOTOWANIA** — prowadzący wskazał NAT64 jako zagadnienie do doczytania. DNS64 może syntetyzować rekord AAAA, a NAT64 tłumaczy ruch IPv6 klienta do serwera IPv4 w zaprojektowanej sieci przejściowej. To mechanizm współistnienia IPv6 i IPv4, a nie dowód, że IPv6 wymaga translacji NAT do zwykłego routingu.

### Najważniejsze informacje do zapamiętania

- Prefiks CIDR wyznacza część sieciową adresu; najdłuższe dopasowanie prefiksu wybiera najbardziej szczegółową trasę.
- Klasy A/B/C są historyczne; współczesny przydział i routing korzystają z CIDR.
- IPv6 zawiera różne typy adresów, m.in. global unicast, link-local, ULA i multicast; nie sprowadza się do adresów publicznych.

### Pytania kontrolne

**1. Ile adresów całkowitych i typowych adresów hostów ma podsieć IPv4 `/29`?**

Odpowiedź: Pozostają 3 bity hosta, więc jest 2³ = 8 adresów całkowitych. W typowej podsieci Ethernet IPv4 6 adresów wykorzystuje się dla hostów, ponieważ adres sieci i broadcast są zarezerwowane.

**2. Kiedy host IPv6 używa adresu link-local?**

Odpowiedź: Do komunikacji w obrębie lokalnego łącza, np. z sąsiadami i przy wykrywaniu routera. Adresy link-local z `fe80::/10` nie są routowane między łączami.

## Protokoły pomocnicze warstwy sieciowej i autokonfiguracja: ICMP, IGMP, DHCP <a id="sec-7"></a>

[Uzupełnienie materiałów] ICMP, IGMP i DHCP to protokoły sterujące lub konfiguracyjne używane obok IP; zostały tu dodane jako podstawowy kontekst techniczny.

### Protokół ICMP (Internet Control Message Protocol) <a id="sec-7-1"></a>

Hasło: [ICMP](#term-icmp); przykład diagnozy ping znajduje się w [sekcji 12.2](#sec-12-2).

ICMPv4 (RFC 792, numer protokołu IP = 1) oraz ICMPv6 (RFC 4443, Next Header = 58) to protokoły sterujące i diagnostyczne warstwy 3, wykorzystywane przez urządzenia sieciowe do raportowania błędów transmisji oraz wymiany komunikatów kontrolnych. Mimo że komunikaty ICMP są przenoszone wewnątrz pakietów IP, klasyfikuje się je jako integralną część warstwy sieciowej.

| **Typ / Kod ICMPv4**  | **Nazwa komunikatu**        | **Znaczenie i rola diagnostyczna**                                                                                                                                                                                                                                                                                                              |
| --------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Typ 8 / Kod 0**     | Echo Request                | Żądanie echa wysyłane przez narzędzie ping w celu sprawdzenia osiągalności hosta.                                                                                                                                                                                                                                                               |
| **Typ 0 / Kod 0**     | Echo Reply                  | Odpowiedź echa potwierdzająca osiągalność hosta i pozwalająca zmierzyć czas RTT (Round-Trip Time).                                                                                                                                                                                                                                              |
| **Typ 3 / Kody 0–15** | Destination Unreachable     | Cel nieosiągalny. Najważniejsze kody: Kod 0 (Network Unreachable – brak trasy do sieci), Kod 1 (Host Unreachable – host nieosiągalny; przyczyną może być m.in. problem z warstwą łącza, trasa lub polityka filtracji), Kod 3 (Port Unreachable – port UDP zamknięty), Kod 4 (Fragmentation Needed and DF set – kluczowy dla mechanizmu PMTUD!). |
| **Typ 11 / Kod 0**    | Time Exceeded (TTL Expired) | Czas życia pakietu (TTL) spadł do zera w tranzycie. Wykorzystywany przez narzędzie traceroute / tracert do odkrywania kolejnych routerów na trasie (wysyłanie pakietów z TTL = 1, 2, 3...).                                                                                                                                                     |
| **Typ 5 / Kody 0–3**  | Redirect                    | Informacja od routera dla hosta o istnieniu lepszej bramy dla danego celu w tej samej sieci lokalnej (często blokowany ze względów bezpieczeństwa).                                                                                                                                                                                             |

### Protokół IGMP (Internet Group Management Protocol) <a id="sec-7-2"></a>

IGMP (RFC 3376 – IGMPv3, numer protokołu IP = 2) działa w sieciach IPv4 pomiędzy hostami a lokalnym routerem multicastowym. Służy do dynamicznego zgłaszania przez hosty chęci dołączenia do konkretnej grupy multicastowej (np. transmisja IPTV, wideokonferencja) lub jej opuszczenia.

- **IGMP Snooping na przełącznikach L2:** Bez odpowiedniej informacji o odbiorcach część przełączników może zalewać nieznany multicast; zachowanie zależy od implementacji i konfiguracji. Funkcja IGMP Snooping pozwala przełącznikowi „podsłuchiwać” komunikaty IGMP Membership Report/Leave między hostami a routerem i kierować strumień multicastowy wyłącznie na te porty, do których podłączeni są subskrybenci danej grupy. W sieciach IPv6 rolę IGMP pełni protokół MLD (Multicast Listener Discovery, część ICMPv6).

### Protokół DHCP (Dynamic Host Configuration Protocol) i SLAAC <a id="sec-7-3"></a>

Hasło: [DHCP](#term-dhcp); porównaj z [autokonfiguracją IPv6](#sec-6-5-1).

DHCP (RFC 2131) to protokół warstwy aplikacji wykorzystujący warstwę transportową UDP (port serwera: UDP 67, port klienta: UDP 68). Umożliwia automatyczne przydzielanie hostom w sieci parametrów konfiguracyjnych IPv4 na określony czas dzierżawy (Lease Time): adresu IP, maski podsieci, bramy domyślnej (Default Gateway) oraz adresów serwerów DNS.

**Wymiana komunikatów DORA:** Proces uzyskiwania adresu DHCP składa się z czterech kroków (akronim DORA):

**Diagram 7.3-A — Wymiana DORA podczas uzyskiwania konfiguracji DHCP.** <a id="fig-diagram-7-3-a-wymiana-dora-podczas-uzyskiwania-konfiguracji-dhcp"></a>

```mermaid
sequenceDiagram
  participant C as Klient DHCP
  participant S as Serwer DHCP
  C->>S: Discover · broadcast w segmencie
  S-->>C: Offer · broadcast lub unicast
  C->>S: Request · wybór oferty
  S-->>C: ACK · przydzielenie dzierżawy
  Note over C,S: Relay może przekazać komunikaty między podsieciami
```

- **1. DHCP Discover (Klient -\> Broadcast 255.255.255.255, UDP 68 -\> 67):** Klient nieposiadający jeszcze adresu IP (źródłowy IP 0.0.0.0) rozgłasza w sieci lokalnej poszukiwanie serwerów DHCP.

- **2. DHCP Offer (Serwer -\> Broadcast lub Unicast, UDP 67 -\> 68):** Dostępne serwery DHCP odpowiadają propozycją dzierżawy wolnego adresu IP wraz z maską, bramą, DNS i czasem dzierżawy.

- **3. DHCP Request (Klient -\> Broadcast 255.255.255.255, UDP 68 -\> 67):** Klient wybiera jedną z ofert (zazwyczaj pierwszą otrzymaną) i rozgłasza ten wybór, aby poinformować wybrany serwer o akceptacji, a pozostałe serwery o zwolnieniu zarezerwowanych adresów.

- **4. DHCP Ack (Serwer -\> Klient, UDP 67 -\> 68):** Wybrany serwer potwierdza przydzielenie dzierżawy, zapisuje powiązanie (MAC \<-\> IP) w swojej bazie i kończy proces.

- **DHCP Relay Agent (ip helper-address):** Ponieważ komunikaty DHCP Discover są rozgłoszeniowe (broadcast), domyślnie nie przechodzą przez routery. Aby jeden centralny serwer DHCP mógł obsługiwać wiele podsieci/VLAN-ów, na routerze konfigurowany jest agent przekazywania DHCP Relay, który zamienia broadcast z podsieci klienckiej na pakiet unicast kierowany bezpośrednio do serwera DHCP.

- **Autokonfiguracja w IPv6 (SLAAC i DHCPv6):** Host może użyć SLAAC (RFC 4862): router ogłasza prefiks i parametry w Router Advertisement, a host tworzy adres i sprawdza jego unikalność przez DAD. Identyfikator nie musi pochodzić z MAC; systemy mogą używać stabilnych lub tymczasowych identyfikatorów prywatnościowych. DHCPv6 może dostarczać dodatkowe albo pełne parametry zależnie od flag RA i polityki sieci (UDP 546 klient / 547 serwer).

### Najważniejsze informacje do zapamiętania

- ICMP przekazuje komunikaty diagnostyczne i błędy IP; IGMP zarządza członkostwem IPv4 w grupach multicast.
- DHCPv4 przydziela konfigurację dynamicznie; SLAAC i DHCPv6 zapewniają mechanizmy autokonfiguracji IPv6.
- Multicast kieruje ruch do grupy odbiorców, a broadcast IPv4 obejmuje domenę rozgłoszeniową.

### Pytania kontrolne

**1. Jak przebiega typowa wymiana DHCPv4 DORA?**

Odpowiedź: Klient wysyła Discover, serwer odpowiada Offer, klient prosi o wybraną konfigurację przez Request, a serwer potwierdza ją komunikatem Acknowledgment. Relay może przekazać wymianę pomiędzy podsieciami.

**2. Czy ping potwierdza, że działa usługa DNS lub WWW?**

Odpowiedź: Nie. Ping bada odpowiedź ICMP do adresu IP. Usługa może nie działać mimo odpowiedzi ping, np. przez zamknięty port, błąd konfiguracji aplikacji albo niesprawne rozwiązywanie nazwy.

## Routing statyczny, dynamiczny oraz komunikacja między VLAN-ami <a id="sec-8"></a>

### Komunikacja między VLAN-ami (Inter-VLAN Routing) \[Wykład / Tablica\] <a id="sec-8-1"></a>

Ponieważ każdy VLAN jest odizolowaną domeną rozgłoszeniową w warstwie 2, wymiana danych pomiędzy hostami należącymi do różnych VLAN-ów wymaga użycia urządzenia warstwy 3 (routera lub przełącznika warstwy 3). Na wykładach i tablicy omówiono dwa główne warianty realizacji tego połączenia:

- **1. Router-on-a-Stick (Router na patyku):** Pojedynczy fizyczny interfejs routera połączony jest z portem przełącznika w trybie Trunk (przenoszącym wiele tagowanych VLAN-ów). Na routerze tworzone są wirtualne podinterfejsy (subinterfaces, np. eth0.100, eth0.101 w Linux lub Gi0/0.100 w Cisco), z których każdy obsługuje tag 802.1Q konkretnego VLAN-u i posiada adres IP będący bramą domyślną dla hostów w tym VLAN-ie.

- **2. Przełącznik warstwy 3 (Switch L3) – interfejsy SVI / IRB:** W nowoczesnych sieciach routing między VLAN-ami realizowany jest sprzętowo (z prędkością łącza – wire-speed) bezpośrednio na przełączniku warstwy 3 za pomocą wirtualnych interfejsów warstwy 3 przypisanych do VLAN-ów: nazywanych SVI (Switched Virtual Interface, np. interface Vlan100 w Cisco) lub IRB (Integrated Routing and Bridging w Juniper) \[Wykład\].

**Interfejs fizyczny a logiczny:** Port Ethernet jest interfejsem fizycznym. Na porcie trunk można skonfigurować wiele podinterfejsów logicznych, z których każdy obsługuje przypisany VLAN i zwykle otrzymuje własny adres IP. Podinterfejs nie jest kolejnym gniazdem ani osobną kartą — współdzieli fizyczne łącze i jego przepustowość. Nie istnieje jedna wspólna dla wszystkich urządzeń maksymalna liczba podinterfejsów: zależy ona od systemu, sterownika i platformy. Limit 4094 użytecznych identyfikatorów VLAN wynika z pola VID i nie gwarantuje, że dowolny router lub komputer obsłuży tyle logicznych interfejsów.

#### Przykład adresacji Inter-VLAN z tablicy

Każdy VLAN jest osobną domeną rozgłoszeniową L2. Routing między nimi wymaga bram warstwy 3. Typowo każdemu VLAN-owi przypisuje się własną, niepokrywającą się podsieć. To dobra praktyka projektowa, a nie wymóg IEEE. Konfiguracja tej samej podsieci na dwóch niezależnych interfejsach L3 routera zwykle jest odrzucana albo wymaga funkcji specyficznej dla platformy i może utrudniać wybór trasy.

W przykładzie są dwa hosty i jedna brama w każdym VLAN-ie, czyli trzy adresy hostów. Najmniejsza typowa podsieć IPv4, która mieści je z adresem sieci i broadcastem, to `/29`.

| VLAN | Podsieć          | Brama         | Hosty                          | Broadcast      |
| ---- | ---------------- | ------------- | ------------------------------ | -------------- |
| 101  | `192.168.0.0/29` | `192.168.0.1` | `192.168.0.2`, `192.168.0.3`   | `192.168.0.7`  |
| 100  | `192.168.0.8/29` | `192.168.0.9` | `192.168.0.10`, `192.168.0.11` | `192.168.0.15` |

Prefiks `/29` ma 8 adresów łącznie i zwykle 6 adresów hostów po odjęciu adresu sieci oraz broadcastu. Pierwszy użyteczny adres często wybiera się na bramę, ale to konwencja administracyjna, a nie wymaganie protokołu.

**Diagram 8.1-A — Ruch pomiędzy VLAN-ami przez bramę warstwy trzeciej.** <a id="fig-diagram-8-1-a-ruch-pomi-dzy-vlan-ami-przez-bram-warstwy-trzeciej"></a>

```mermaid
flowchart LR
  H101a["Host 192.168.0.2"] ---|"access · VLAN 101"| SW["Przełącznik"]
  H101b["Host 192.168.0.3"] ---|"access · VLAN 101"| SW
  H100a["Host 192.168.0.10"] ---|"access · VLAN 100"| SW
  H100b["Host 192.168.0.11"] ---|"access · VLAN 100"| SW
  SW ---|"trunk 802.1Q · VLAN 100 i 101"| R["Router L3<br/>brama VLAN 101: 192.168.0.1<br/>brama VLAN 100: 192.168.0.9"]
```

### Topologia H1–H6, RT1–RT5 i przełącznik rdzeniowy <a id="sec-8-1-1"></a>

Dane z dwóch kolejnych ujęć tablicy zebrano w [Diagramie 8.1.1-A](#sec-8-1-1), który pokazuje rozbudowę tej samej topologii: najpierw lewą część z hostami H1–H4 i rdzeniem, a następnie dodatkowe połączenie w górnej części oraz gałęzie z RT3, RT4 i RT5. Diagram zachowuje czytelne elementy z obu ujęć. Nie dopisuje adresów, których nie da się pewnie odczytać.

**Diagram 8.1.1-A — Topologia z hostami, routerami i przełącznikiem rdzeniowym.** <a id="fig-diagram-8-1-1-a-topologia-z-hostami-routerami-i-prze-cznikiem-rdzeniowym"></a>

```mermaid
flowchart LR
    H1["H1<br/>192.168.100.10/24"]
    H2["H2<br/>10.0.0.10/30"]
    H3["H3<br/>172.16.0.10/25"]
    H4["H4<br/>192.168.100.11/24"]
    SW1["SW1"]
    SW2["SW2"]
    RT1(["RT1"])
    RT2(["RT2"])
    CORE["SW CORE"]
    RT3(["RT3"])
    RT4(["RT4"])
    SW3["SW3"]
    SW4["SW4"]
    H5["H5"]
    H6["H6"]
    RT5(["RT5"])

    H1 ---|"VLAN 200"| SW1
    H2 ---|"VLAN 300"| SW1
    H3 ---|"VLAN 300"| SW2
    H4 ---|"VLAN 200"| SW2
    SW1 ---|"VLAN 200 i 300; tryb portu nieczytelny"| RT1
    SW2 ---|"VLAN 200 i 300; tryb portu nieczytelny"| RT2
    RT1 ---|"V2; 172.16.1.1/30 na schemacie"| CORE
    RT2 ---|"V3; 172.16.1.2/30 na schemacie"| CORE
    CORE --- RT3
    CORE --- RT4
    RT1 -.->|"dodatkowe łącze z późniejszego zapisu; adresy nieczytelne"| RT3
    RT3 --- SW3
    SW3 --- H5
    SW3 --- RT5
    RT4 --- SW4
    SW4 --- H6
    SW4 --- RT5
```

Hosty H1 i H4 mają adresy z tej samej podsieci `192.168.100.0/24`, mimo że znajdują się w różnych gałęziach routowanych. To nie jest poprawny, typowy projekt adresacji i może uniemożliwić ich komunikację: host uznaje drugi adres za lokalny i wysyła zapytanie ARP w swoim segmencie zamiast przekazać pakiet bramie. Poprawnym rozwiązaniem projektowym są różne, niepokrywające się podsieci dla odrębnych segmentów L3. Trasy hostowe `/32` z dalszej części materiału ilustrują ćwiczenie ze schematu, ale same nie zmieniają decyzji hosta o wysłaniu ARP.

| Element schematu | Odczyt i znaczenie                                                                                                                                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| H1–H4            | Adresy IPv4 i prefiksy widoczne przy hostach; H1/H4 powielają prefiks `/24`.                                                                                                                                                                                       |
| SW1, SW2         | Przenoszą oznaczone na tablicy VLAN-y 200 i 300. Szkic nie pozwala ustalić trybu wszystkich połączeń ani tego, czy identyczne numery VLAN tworzą wspólną domenę L2.                                                                                                |
| RT1, RT2         | Łączą segmenty dostępowe z dalszą częścią sieci. Adresy bram są czytelne w materiałach tekstowych dla RT1; dla interfejsu RT2 w VLAN 300 opracowania AI podają zarówno `172.16.0.1/25`, jak i `172.16.0.11/25`, a materiały źródłowe nie rozstrzygają tej różnicy. |
| SW CORE          | Element rdzeniowy pośredniczący pomiędzy gałęziami. Adresy `172.16.1.1/30` i `172.16.1.2/30` zapisano przy RT1 i RT2, ale oznaczenia `V2` i `V3` są różne.                                                                                                         |
| RT3–RT5          | Dodatkowe routery i odgałęzienia z hostami H5/H6; brak czytelnej adresacji, masek i konfiguracji routingu.                                                                                                                                                         |

> [!WARNING]
> Jeśli `V2` i `V3` oznaczają dwa różne VLAN-y L2, interfejsy RT1 i RT2 nie mogą bez dodatkowego mechanizmu wymieniać ramek jako członkowie jednej podsieci `172.16.1.0/30`. Wymagałoby to wspólnego segmentu L2 albo routingu na przełączniku warstwy 3. Zapis tablicy nie pokazuje konfiguracji SW CORE, więc nie da się potwierdzić, które rozwiązanie zastosowano.

#### Połączony schemat routingu statycznego i NAT z tablicy <a id="sec-8-1-2"></a>

[Diagram 8.1.2-A](#fig-diagram-8-1-2-a-routing-statyczny-i-nat-w-topologii-z-wyk-adu) łączy etapy z notatek `kompleksowy_schemat_sieciowy.md` i wariantu PlantUML z `ADD2/schematy/schemat_topologii_sieciowej_routing_statyczny_i_nat.md`: urządzenia dostępowe, przypisania VLAN, routery RT1/RT2, SW CORE, dodatkowe łącze RT1–RT3, odgałęzienia RT3–RT5, trasy statyczne oraz punkt, w którym notatka umieszcza regułę MASQUERADE. Przy połączeniach, których trybu nie potwierdzają materiały źródłowe, zaznaczono niepewność.

**Diagram 8.1.2-A — Routing statyczny i NAT w topologii z wykładu.** <a id="fig-diagram-8-1-2-a-routing-statyczny-i-nat-w-topologii-z-wyk-adu"></a>

```mermaid
flowchart LR
  H1["H1<br/>192.168.100.10/24"] ---|"access VLAN 200"| SW1["SW1"]
  H2["H2<br/>10.0.0.10/30"] ---|"access VLAN 300"| SW1
  SW1 ---|"VLAN 200: 192.168.100.1/24<br/>VLAN 300: 10.0.0.9/30<br/>tryb łącza niepewny"| RT1["RT1<br/>Router L3"]
  H3["H3<br/>172.16.0.10/25"] ---|"access VLAN 300"| SW2["SW2"]
  H4["H4<br/>192.168.100.11/24"] ---|"access VLAN 200"| SW2
  SW2 ---|"VLAN 300: brama .1 albo .11/25<br/>VLAN 200: 192.168.100.2/24<br/>tryb łącza niepewny"| RT2["RT2<br/>Router L3"]
  RT1 ---|"172.16.1.1/30<br/>oznaczenie V2"| CORE["SW CORE"]
  RT2 ---|"172.16.1.2/30<br/>oznaczenie V3"| CORE
  RT1 -.->|"dodatkowy link; adresy nieczytelne"| RT3["RT3"]
  CORE --- RT3
  CORE --- RT4["RT4"]
  RT3 --- SW3["SW3"]
  SW3 --- H5["H5"]
  SW3 --- RT5["RT5"]
  RT4 --- SW4["SW4"]
  SW4 --- H6["H6"]
  SW4 --- RT5
  RT1 -.->|"przykładowa translacja źródłowa; reguła z tablicy wymaga poprawienia"| NAT["SNAT / MASQUERADE<br/>nat/POSTROUTING<br/>wyjście eth0"]
  NAT -.->|"ruch po translacji"| CORE
```

**Jak czytać ruch i trasy:**

1. H1–H4 wysyłają ramki do przełączników dostępowych. Porty użytkowników są oznaczone VLAN 200 lub 300; przełącznik przypisuje nietagowane ramki hosta do właściwego VLAN-u.
2. Dla ruchu poza swoją podsieć host wysyła pakiet do bramy. RT1 i RT2 wykonują routing L3 między podsieciami przypisanymi do ich interfejsów/VLAN-ów.
3. W ćwiczeniu RT1 ma trasę do `172.16.0.0/25` przez `172.16.1.2`, a RT2 — trasę do `10.0.0.8/30` przez `172.16.1.1`. Trasy hostowe `/32` do H1/H4 pokazano jako osobne obejście ćwiczeniowe. Właściwe polecenia Linux i założenia są w [studium tras statycznych](#sec-8-2).
4. SW CORE może jedynie przełączać ramki albo może routować — dostępny zapis tablicy tego nie rozstrzyga. Jeżeli V2 i V3 są różnymi VLAN-ami L2, adresy `.1/30` i `.2/30` nie utworzą wspólnej podsieci na zwykłym przełączniku L2. Musi istnieć wspólny VLAN tranzytowy albo routing na urządzeniu L3.
5. Na tablicy pokazano regułę NAT jako skrót, a dalszy ruch opisywano jako ruch wychodzący przez `eth0`. Prawidłowa translacja MASQUERADE dla źródła jest wykonywana w `nat/POSTROUTING`; wymaga także włączonego routingu IPv4 oraz odrębnych reguł zezwalających w łańcuchu filtrowania. Diagram traktuje NAT jako dodatkową funkcję na RT1, a nie rozwiązanie problemu H1–H4.

**Sprzeczności, których Diagram 8.1.2-A nie może rozstrzygnąć:**

- Adres bramy H3 występuje jako `172.16.0.1/25` w jednym opracowaniu i `172.16.0.11/25` w drugim; zapis tablicy nie potwierdza jednoznacznie wartości. Obie wersje są widoczne na diagramie jako nierozstrzygnięte.
- H1 oraz H4 znajdują się w osobnych segmentach, ale oba mają adresy `192.168.100.0/24`. Hosty uznają drugi adres za lokalny i wysyłają ARP zamiast pakietu do bramy. Sama trasa `/32` na routerach nie zmienia tej decyzji hosta. Poprawnym projektem są unikalne, niepokrywające się podsieci.
- W kolejnych wariantach schematu występują różne wartości maski NAT (`/24` i `/26`) oraz zakresy nazwane w diagramach jako `VLAN 100`, `VLAN 200`, `V2` i `V3`. Mogą opisywać różne etapy lub być niespójnością notatek. Nie należy łączyć ich w jedną gotową konfigurację bez potwierdzenia.
- Dodatkowe łącze RT1–RT3 pojawia się w późniejszym wariancie zapisu tablicy, ale jego adresacja jest nieczytelna; oznaczono je jako łącze, nie przypisano podsieci.
- H5/H6 oraz RT5 mają połączenia pokazane na tablicy, ale brakuje pewnych adresów i masek. Diagram zachowuje relacje kablowe i nie dopisuje konfiguracji routingu.

**MASQUERADE nie naprawia nakładającej się adresacji.** Reguła NAT zmienia wskazane pola pakietu w określonym kierunku. Nie powoduje, że H1 zacznie wysyłać zapytanie do bramy zamiast ARP dla H4. Do rozwiązania problemu stosuje się plan adresacji bez nakładających się prefiksów albo świadomie zaprojektowaną translację/Proxy ARP — po stronie hostów, tras i filtrów — a nie samą regułę SNAT.

### Tablica routingu: trasy Connected, statyczne i dynamiczne oraz AD <a id="sec-8-2"></a>

Hasło: [FIB](#term-fib). Wzajemne działanie tras, metryki i AD omawia ta sekcja; [BGP](#sec-8-3-5) i [OSPF](#sec-8-3-1) są opisane dalej.

RIB (Routing Information Base) przechowuje trasy znane routerowi. Wybrane trasy są przekazywane do FIB (Forwarding Information Base) lub równoważnej struktury używanej przy przekazywaniu pakietów; sposób i sprzętowa realizacja zależą od platformy.

- **Zasada najdłuższego dopasowania prefiksu (Longest Prefix Match – LPM):** Podczas przekazywania pakietu router wybiera spośród pasujących tras zainstalowanych w FIB tę o najdłuższym prefiksie (najbardziej szczegółową): np. `/32` wygrywa z `/25`, a `/25` z `/24`; trasa domyślna `0.0.0.0/0` pasuje do reszty adresów. Wybór źródła trasy dla tego samego prefiksu i jej instalacja w RIB to wcześniejszy etap.

- **Dystans administracyjny (Administrative Distance – AD):** lokalna, zależna od producenta miara zaufania do źródła trasy; nie jest polem protokołu routingu ani wartością używaną globalnie. W Cisco IOS niższa AD wybiera źródło trasy, gdy kilka źródeł zgłasza ten sam prefiks. Po instalacji tras w RIB, przekazywanie pakietu wybiera najdłuższe dopasowanie prefiksu w tablicy FIB. AD nie zastępuje reguły LPM.

**Dwa osobne pytania routingu.** Kolejność ilustruje [Diagram 8.2-A](#fig-diagram-8-2-a-od-kandydat-w-routingu-do-przekazania-pakietu); przykład kilku nakładających się tras pokazuje [Diagram 8.2-B](#fig-diagram-8-2-b-lpm-wybiera-najbardziej-szczeg-ow-pasuj-c-tras). Najpierw router ustala, jaką trasę do danego prefiksu wstawić do RIB: protokół może porównać własną metrykę, a urządzenie może porównać zaufanie do różnych źródeł (np. AD w Cisco). Potem, przy obsłudze konkretnego pakietu, router wyszukuje w FIB najdłuższy prefiks obejmujący adres docelowy. Metryka i AD nie zastępują LPM, bo odpowiadają na inne pytania.

**Diagram 8.2-A — Od kandydatów routingu do przekazania pakietu.** <a id="fig-diagram-8-2-a-od-kandydat-w-routingu-do-przekazania-pakietu"></a>

```mermaid
flowchart TD
  SRC["Connected, static, OSPF, BGP…"] --> C["Kandydaci do tego samego prefiksu"]
  C --> M["Metryka protokołu<br/>wybór wewnątrz danego protokołu"]
  M --> AD["Preferencja źródła<br/>np. AD na Cisco"]
  AD --> RIB["Wybrana trasa w RIB"]
  RIB --> FIB["Trasa zainstalowana w FIB"]
  PKT["Pakiet: adres docelowy"] --> LPM["LPM: najdłuższy pasujący prefiks"]
  FIB --> LPM
  LPM --> NH["Next hop / interfejs wyjściowy"]
```

**Interpretacja Diagramu 8.2-A — od informacji routingu do przekazania pakietu.** <a id="fig-rysunek-8-2-a-od-informacji-routingu-do-przekazania-pakietu"></a> Metryka i AD dotyczą wyboru trasy wśród kandydatów do tej samej sieci, a LPM wybiera najbardziej szczegółowy zainstalowany prefiks pasujący do adresu pakietu. W konkretnym systemie RIB/FIB, tie-breakery i instalacja tras mogą mieć dodatkowe reguły.

Przykład: tablica zawiera trasę domyślną, trasę do `10.20.0.0/16`, dokładniejszą `10.20.8.0/21` i jeszcze dokładniejszą `10.20.8.64/26`. Pakiet do `10.20.8.70` pasuje do wszystkich czterech, ale kierowany jest według `/26`, bo to najdłuższy prefiks. Pakiet do `10.20.8.200` nie należy do zakresu `/26`, więc użyje `/21`; pakiet do `10.20.20.1` użyje `/16`, a cel spoza tych zakresów — trasy domyślnej.

| Trasa           | Zakres adresów            | Pasuje do `10.20.8.70`? | Wynik                            |
| --------------- | ------------------------- | ----------------------- | -------------------------------- |
| `0.0.0.0/0`     | Wszystkie adresy IPv4     | Tak                     | Najmniej szczegółowa — przegrywa |
| `10.20.0.0/16`  | `10.20.0.0–10.20.255.255` | Tak                     | Przegrywa z dłuższymi prefiksami |
| `10.20.8.0/21`  | `10.20.8.0–10.20.15.255`  | Tak                     | Przegrywa z `/26`                |
| `10.20.8.64/26` | `10.20.8.64–10.20.8.127`  | Tak                     | Zostaje wybrana przez LPM        |

**Diagram 8.2-B — LPM wybiera najbardziej szczegółową pasującą trasę.** <a id="fig-diagram-8-2-b-lpm-wybiera-najbardziej-szczeg-ow-pasuj-c-tras"></a>

```mermaid
flowchart LR
  D["10.20.8.70"] --> A["/0 · pasuje"]
  D --> B["10.20.0.0/16 · pasuje"]
  D --> C["10.20.8.0/21 · pasuje"]
  D --> E["10.20.8.64/26 · pasuje i wygrywa"]
```

**Interpretacja Diagramu 8.2-B — wybór najdokładniejszej trasy.** <a id="fig-rysunek-8-2-b-wyb-r-najdok-adniejszej-trasy"></a> Wstawione trasy muszą być poprawne i aktywne; rysunek ilustruje samą regułę LPM, nie mechanizm ustalania AD.

| **Przykładowe źródło trasy / Cisco IOS**               | **Dystans Administracyjny (AD)** | **Typ / Charakterystyka**                                                                                                                            |
| ------------------------------------------------------ | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trasa bezpośrednio podłączona (Connected / Direct)** | 0                                | Sieć skonfigurowana bezpośrednio na aktywnym interfejsie routera.                                                                                    |
| **Trasa statyczna (Static Route)**                     | 1                                | Trasa wpisana ręcznie przez administratora (np. ip route add ...).                                                                                   |
| **eBGP (External BGP)**                                | 20                               | Zewnętrzny protokół routingu między systemami autonomicznymi; AD 20 to domyślna wartość Cisco IOS, a nie parametr BGP.                               |
| **EIGRP (wewnętrzny)**                                 | 90                               | Protokół wektora odległości; RFC 7868 opisuje EIGRP informacyjnie. Wartości AD podane obok są domyślne dla Cisco IOS.                                |
| **IGRP**                                               | 100                              | Historyczny, przestarzały protokół Cisco (zastąpiony przez EIGRP) \[Wykład\].                                                                        |
| **OSPF (Open Shortest Path First)**                    | 110                              | Najpopularniejszy wewnętrzny protokół routingu stanu łącza (link-state).                                                                             |
| **IS-IS (Intermediate System to Intermediate System)** | 115                              | Przykładowa domyślna AD w Cisco IOS; nie jest parametrem protokołu. Protokół stanu łącza stosowany głównie w sieciach operatorskich i szkieletowych. |
| **RIP v1 / v2**                                        | 120                              | Prosty protokół wektora odległości (metryka: liczba przeskoków, limit 15 hopów).                                                                     |
| **EIGRP zewnętrzny (External)**                        | 170                              | Trasy redystrybuowane do domeny EIGRP z zewnątrz.                                                                                                    |
| **iBGP (Internal BGP)**                                | 200                              | Wewnętrzny BGP używany wewnątrz jednego systemu autonomicznego (AS).                                                                                 |

**Studium przypadku z tablicy (27.11.2026) – routing statyczny i trasy hostowe:** zapis z tablicy, odtworzony w Diagramie 8.2-C, podaje H1 `192.168.100.10/24` i H4 `192.168.100.11/24` w odrębnych segmentach VLAN 200, H2 `10.0.0.10/30` w VLAN 300 za RT1 oraz H3 `172.16.0.10/25` w VLAN 300 za RT2. RT1 i RT2 łączy sieć tranzytowa `172.16.1.0/30` (odpowiednio `.1` i `.2`). Część ręcznie zapisanych adresów interfejsów routerów jest nieczytelna; poniższe polecenia statycznych tras są natomiast czytelne.

```bash
# RT1:
ip route add 172.16.0.0/25 via 172.16.1.2
ip route add 192.168.100.11/32 via 172.16.1.2

# RT2:
ip route add 10.0.0.8/30 via 172.16.1.1
ip route add 192.168.100.10/32 via 172.16.1.1
```

Trasa `/32` jest bardziej szczegółowa niż trasa do `192.168.100.0/24`, więc podczas wyszukiwania trasy przez router wygrywa dzięki *Longest Prefix Match*. To przykład dydaktyczny z powielonym prefiksem po dwóch stronach. Host H1 i H4, każdy z maską `/24`, uznaje drugi adres za lokalny i najpierw wysyła ARP w swoim VLAN-ie. Same statyczne trasy na routerach nie zmieniają tej decyzji hosta. Dlatego nie należy wnioskować, że ten przykład zapewnia bezpośrednią łączność H1↔H4; do takiej łączności potrzebna byłaby dodatkowa konfiguracja hostów albo poprawny, niepokrywający się plan adresacji. Hosty z innych podsieci mogą natomiast dotrzeć do wskazanych adresów przez bramy i trasy `/32`.

**Diagram 8.2-C — Topologia przykładu tras statycznych RT1–RT2.** <a id="fig-diagram-8-2-c-topologia-przyk-adu-tras-statycznych-rt1-rt2"></a>

```mermaid
flowchart LR
  H2["H2 10.0.0.10/30<br/>VLAN 300"] --> SW1[SW1]
  SW1 --> RT1["RT1 172.16.1.1/30"]
  RT1 --> CORE["SW CORE<br/>sieć tranzytowa 172.16.1.0/30"]
  CORE --> RT2["RT2 172.16.1.2/30"]
  RT2 --> SW2[SW2]
  SW2 --> H3["H3 172.16.0.10/25<br/>VLAN 300"]
  SW1 --> H1["H1 192.168.100.10/24<br/>VLAN 200"]
  SW2 --> H4["H4 192.168.100.11/24<br/>VLAN 200"]
```

### Protokoły routingu dynamicznego: OSPF, BGP i IS-IS <a id="sec-8-3"></a>

Protokoły dynamiczne wymieniają informacje o osiągalnych sieciach i aktualizują trasy po zmianie topologii. Nie zastępują planu adresacji ani polityki bezpieczeństwa: administrator nadal decyduje, jakie prefiksy wolno ogłaszać i przyjmować.

- **OSPF (Open Shortest Path First)** jest wewnętrznym protokołem routingu stanu łącza (**IGP**, *Interior Gateway Protocol*). OSPFv2 opisuje RFC 2328; OSPFv3, określony początkowo w RFC 5340, obsługuje m.in. IPv6.
- **BGP (Border Gateway Protocol)** jest protokołem wektora ścieżki używanym do wymiany tras pomiędzy systemami autonomicznymi oraz do polityk routingu wewnątrz AS. BGP-4 opisuje RFC 4271; sesja BGP działa przez TCP, zwykle na porcie 179.
- **IS-IS (Intermediate System to Intermediate System)** jest wewnętrznym protokołem stanu łącza standaryzowanym w ISO/IEC 10589. Przenosi informacje routingu bezpośrednio w ramkach warstwy łącza, a nie w datagramach IP.

#### OSPF: LSDB, LSA i obliczanie tras <a id="sec-8-3-1"></a>

Router OSPF opisuje lokalne łącza za pomocą **LSA** (*Link-State Advertisement* — ogłoszeń stanu łącza). Routery w tym samym obszarze synchronizują **LSDB** (*Link-State Database* — bazę stanu łączy). Każdy router oblicza z tej bazy drzewo najkrótszych ścieżek algorytmem SPF (*Shortest Path First*, algorytm Dijkstry) i instaluje wybrane trasy. W odrębnych obszarach LSDB nie musi być identyczna; routery graniczne przekazują pomiędzy obszarami informacje o prefiksach.

OSPF nie używa TCP ani UDP: w IPv4 jest przenoszony bezpośrednio przez IP jako numer protokołu 89. W OSPFv2 grupy multicast to `224.0.0.5` (wszystkie routery OSPF w segmencie) i `224.0.0.6` (routery DR i BDR). Hello wysyłane do grupy multicast pomaga odkrywać i utrzymywać sąsiadów na wspólnym łączu.

| Typ pakietu OSPF | Nazwa                             | Funkcja w wymianie                                                           |
| ----------------:| --------------------------------- | ---------------------------------------------------------------------------- |
| 1                | Hello                             | Odkrywa i utrzymuje sąsiadów; przenosi m.in. parametry obszaru i interfejsu. |
| 2                | Database Description (DBD)        | Zawiera nagłówki LSA używane do porównania baz podczas synchronizacji.       |
| 3                | Link State Request (LSR)          | Prosi sąsiada o brakujące lub nowsze LSA.                                    |
| 4                | Link State Update (LSU)           | Przenosi pełne aktualizacje LSA.                                             |
| 5                | Link State Acknowledgment (LSAck) | Potwierdza odebrane aktualizacje LSA.                                        |

Warto rozróżnić **sąsiada** (*neighbor*) od **pełnej przyległości** (*adjacency*). Router może widzieć inny router przez Hello, ale nie zawsze synchronizuje z nim bezpośrednio całą bazę. Na łączu punkt–punkt sąsiednie routery zwykle tworzą przyległość. W sieci wielodostępowej typu broadcast wybiera się DR i BDR, a routery tworzą pełne przyległości przede wszystkim z nimi, co ogranicza liczbę relacji i powielonych aktualizacji.

#### Sąsiedztwo i etapy zestawiania OSPF <a id="sec-8-3-2"></a>

Przed zestawieniem przyległości parametry interfejsów muszą być zgodne w zakresie wymaganym przez dany typ sieci: m.in. obszar, typ uwierzytelniania, interwały Hello/Dead i cechy stub. Interfejsy muszą mieć łączność IP. Router ID musi jednoznacznie identyfikować router w domenie OSPF. Dokładne wymagania zależą także od typu łącza i implementacji. Diagram poniżej pokazuje uproszczoną wymianę między routerami, które mają synchronizować LSDB; w sieci broadcast pełne przyległości tworzą przede wszystkim routery z DR/BDR.

```plantuml
@startuml
title Uproszczona wymiana informacji przy zestawianiu przyległości OSPF
participant "Router A" as A
participant "Router B" as B

A -> B: Hello
B --> A: Hello
note over A,B: Dwukierunkowa łączność; stan 2-Way
A -> B: DBD — początkowa synchronizacja (ExStart)
B --> A: DBD — porównanie nagłówków LSA (Exchange)
A -> B: LSR — żądanie brakujących LSA
B --> A: LSU — przekazanie żądanych LSA
A --> B: LSAck — potwierdzenie
note over A,B: Po synchronizacji LSDB przyległość osiąga Full
note over A,B: Każdy router lokalnie uruchamia SPF i wylicza trasy
@enduml
```

W standardowej sekwencji stany obejmują m.in. **Down**, **Init**, **2-Way**, **ExStart**, **Exchange**, **Loading** i **Full**. Nie każda para sąsiadów przechodzi do `Full` — na sieci broadcast routery niebędące DR/BDR mogą pozostać w stanie `2-Way` względem siebie. Wybór ścieżki odbywa się według sumy kosztów łączy. Koszt konfiguruje się albo wylicza według reguł konkretnej platformy; często zależy od przepustowości interfejsu, ale nie jest uniwersalnym pomiarem czasu ani opóźnienia.

#### Obszary OSPF oraz role DR, BDR i ABR <a id="sec-8-3-3"></a>

Obszary OSPF ograniczają zakres informacji o stanie łączy, które router musi przechowywać i przetwarzać. Role routerów opisują ich położenie w strukturze obszarów albo funkcję na danym łączu; role te mogą się nakładać.

##### Area 0 — obszar szkieletowy <a id="sec-8-3-3-1"></a>

Area 0 stanowi szkielet OSPF. W typowej topologii pozostałe obszary łączą się z nim przez routery ABR. Wirtualne łącza są szczególnym mechanizmem naprawy topologii i nie powinny zastępować poprawnego projektu szkieletu.

##### Backbone Router (BR) <a id="sec-8-3-3-2"></a>

**BR** to router mający co najmniej jeden interfejs w Area 0. Może być jednocześnie ABR, jeśli łączy Area 0 z innym obszarem.

##### Area Border Router (ABR) <a id="sec-8-3-3-3"></a>

**ABR** łączy Area 0 z co najmniej jednym innym obszarem OSPF i utrzymuje informacje o obszarach, do których należy. Nie należy mylić skrótu ABR z BR.

##### Designated Router (DR) <a id="sec-8-3-3-4"></a>

**DR** jest wybierany na danej sieci wielodostępowej, aby ograniczyć liczbę relacji wymiany informacji o tej sieci. Wybór zależy od priorytetu interfejsu i Router ID; priorytet 0 wyłącza interfejs z wyborów.

##### Backup Designated Router (BDR) <a id="sec-8-3-3-5"></a>

**BDR** jest routerem zapasowym wybieranym razem z DR. Utrzymuje relacje potrzebne do przejęcia roli DR po awarii. DR i BDR wybiera się osobno dla odpowiednich sieci wielodostępowych; na łączach punkt–punkt tych ról się nie wybiera.

##### Autonomous System Boundary Router (ASBR) <a id="sec-8-3-3-6"></a>

**ASBR** wprowadza do domeny OSPF trasy pochodzące spoza niej, na przykład trasy statyczne lub z innego protokołu routingu.

#### OSPF a MTU oraz przykład RT1–RT3–RT5 <a id="sec-8-3-4"></a>

Pakiet DBD w OSPFv2 zawiera pole **Interface MTU**. Odbiorca odrzuca DBD, jeżeli deklarowana w nim maksymalna wielkość datagramu przekracza to, co może przyjąć na danym interfejsie bez fragmentacji. Niezgodne MTU często zatrzymuje uzgadnianie w stanie `ExStart` albo `Exchange`; taki objaw może mieć też inne przyczyny. Najpierw należy sprawdzić i uzgodnić rzeczywiste MTU na całej ścieżce.

Niektóre platformy, np. Cisco IOS, udostępniają opcję `ip ospf mtu-ignore`. Jest to obejście sprawdzania MTU w wymianie DBD, a nie naprawa łącza. Pominięcie kontroli może dopuścić powstanie sąsiedztwa, podczas gdy większe pakiety OSPF lub ruch danych nadal będą się gubić. W produkcji należy stosować je tylko po zrozumieniu skutków i po potwierdzeniu zgodności MTU.

Schemat RT1–RT3–RT5 z Diagramu 8.1.1-A przedstawia ścieżkę przez routery RT1, RT3 i RT5, a notatka pyta o „bezpośrednią sesję” OSPF między RT1 i RT5. To pytanie dotyczy topologii z rozdziału 8.1.1. Odpowiedź zależy od tego, czy chodzi o przyległość, czy o trasę:

| Pytanie                                                                                        | Odpowiedź                                                                                                                                                                                                                                                     |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Czy RT1 może utworzyć zwykłą bezpośrednią przyległość OSPF z RT5, gdy między nimi routuje RT3? | Nie przez zwykłe przekazywanie IP przez RT3. Pakiety Hello OSPF są lokalne dla łącza i router pośredni ich nie przekazuje. Potrzebne byłoby wspólne łącze L2/pseudowire, tunel lub szczególna konfiguracja wirtualnego łącza spełniająca wymagania protokołu. |
| Czy RT1 może poznać trasę do sieci za RT5?                                                     | Tak. Jeśli RT1 ma przyległość z RT3, a RT3 z RT5, routery poprawnie ogłaszają prefiksy i obszary są zaprojektowane prawidłowo, RT1 może poznać trasę wieloskokową przez RT3. Nie jest to bezpośrednia sesja RT1–RT5.                                          |
| Czy samo MPLS oznacza wspólną domenę L2 dla RT1 i RT5?                                         | Nie. MPLS może transportować ruch L3 albo usługę L2. Dopiero usługa typu VPLS może emulować wspólny segment Ethernet; wtedy nadal trzeba zapewnić zgodny adres IP, MTU i pozostałe parametry OSPF.                                                            |

Schemat pokazuje różnicę między zwykłą trasą przez router pośredni a wspólnym segmentem Ethernet emulowanym przez VPLS:

**Diagram 8.3.4-A — Zwykła trasa L3 a wspólny segment emulowany przez VPLS.** <a id="fig-diagram-8-3-4-a-zwyk-a-trasa-l3-a-wsp-lny-segment-emulowany-przez-vpls"></a>

```mermaid
flowchart TB
  subgraph L3["Zwykły routing L3 — topologia z 8.1.1"]
    direction LR
    R1["RT1"] ---|"sąsiedztwo OSPF"| R3["RT3"]
    R3 ---|"sąsiedztwo OSPF"| R5["RT5"]
  end
  subgraph L2["Wspólny segment Ethernet przez VPLS"]
    direction LR
    R1v["RT1"] --- PE1["PE1"] --- VPN["Sieć operatora<br/>MPLS + VPLS<br/>emulowany segment L2"] --- PE2["PE2"] --- R5v["RT5"]
    R1v -.->|"wymiana Hello OSPF w domenie L2"| R5v
    R5v -.->|"wymiana Hello OSPF w domenie L2"| R1v
  end
```

Wariant VPLS może umożliwić bezpośrednią przyległość RT1–RT5 tylko wtedy, gdy routery są w tej samej podsieci i obszarze OSPF, a usługa przenosi wymagany ruch multicast OSPF (w tym Hello). Muszą też zgadzać się typ sieci OSPF, timery Hello/Dead, uwierzytelnianie, MTU i pozostałe parametry. Samo zestawienie VPLS nie konfiguruje sąsiedztwa.

#### BGP: systemy autonomiczne, sąsiedzi i ASN <a id="sec-8-3-5"></a>

##### System autonomiczny (AS) <a id="sec-8-3-5-1"></a>

**AS** (*Autonomous System*) to sieć lub zbiór sieci zarządzanych według wspólnej polityki routingu. Wymiana tras między AS opiera się współcześnie głównie na BGP.

##### Numer systemu autonomicznego (ASN) <a id="sec-8-3-5-2"></a>

**ASN** (*Autonomous System Number*) identyfikuje AS w BGP. Współczesny BGP obsługuje ASN 4-bajtowe; spotyka się też starszy zapis 2-bajtowy. IANA koordynuje przestrzeń numerów, a przydziałów dokonują właściwe rejestry internetowe.

##### Publiczny ASN <a id="sec-8-3-5-3"></a>

Publiczny ASN to numer przydzielony do użycia w globalnym routingu. Sam fakt, że liczba nie należy do zakresu prywatnego, nie oznacza jeszcze, że została przydzielona ani że można jej użyć. Przydział i ogłaszanie numeru należy uzgodnić z właściwym rejestrem i operatorem.

##### Prywatne ASN <a id="sec-8-3-5-4"></a>

Prywatne ASN służą m.in. laboratoriom i sieciom lokalnym. Nie należy ogłaszać ich jako publicznych ASN w globalnym Internecie; przed ogłoszeniem tras operator może wymagać ich usunięcia albo zastąpienia.

| Rodzaj prywatnego ASN | Zakres                  | Zastosowanie                             |
| --------------------- | -----------------------:| ---------------------------------------- |
| 2-bajtowy             | `64512–65534`           | Użycie lokalne i laboratoria.            |
| 4-bajtowy             | `4200000000–4294967294` | Użycie lokalne w przestrzeni 4-bajtowej. |

##### EGP a eBGP <a id="sec-8-3-5-5"></a>

*Exterior gateway protocol* bywa ogólną nazwą kategorii protokołów routingu między AS. **EGP** oznacza też historyczny protokół o tej nazwie, opisany w [RFC 904](https://www.rfc-editor.org/rfc/rfc904.html). **eBGP** jest natomiast sesją współczesnego BGP między różnymi AS — nie jest dawnym protokołem EGP. BGP-4 opisuje [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271.html).

##### eBGP <a id="sec-8-3-5-6"></a>

**eBGP** (*external BGP*) wymienia trasy między routerami należącymi do różnych AS. Zwykle są to bezpośrednio osiągalni sąsiedzi; konfiguracje wieloskokowe wymagają poprawnej osiągalności oraz odpowiedniego ustawienia TTL.

##### iBGP <a id="sec-8-3-5-7"></a>

**iBGP** (*internal BGP*) wymienia trasy między routerami tego samego AS. Domyślna reguła split-horizon zabrania przekazywania trasy otrzymanej od jednego sąsiada iBGP do kolejnego; większe sieci stosują m.in. route reflectory lub konfederacje.

##### Sąsiad BGP (neighbor / peer) <a id="sec-8-3-5-8"></a>

Sąsiada BGP konfiguruje się jawnie: wskazuje się adres IP, oczekiwany ASN drugiej strony i politykę przyjmowania oraz ogłaszania tras. Sesja BGP korzysta z TCP/179.

#### Atrybuty BGP i polityka wyboru tras <a id="sec-8-3-6"></a>

BGP jest protokołem polityki routingu. Żaden pojedynczy atrybut nie daje uniwersalnej kolejności wyboru na wszystkich platformach; administratorzy ustawiają własną politykę, a implementacje mają dodatkowe reguły rozstrzygania remisów.

##### LOCAL_PREF (Local Preference) <a id="sec-8-3-6-1"></a>

Wskazuje preferencję trasy wewnątrz jednego AS; wyższa wartość jest preferowana. Rozsyła się ją w iBGP, a zwykły eBGP nie przekazuje tego atrybutu dalej. Służy np. do wyboru preferowanego operatora wyjściowego.

##### AS_PATH <a id="sec-8-3-6-2"></a>

To lista numerów AS, przez które przeszło ogłoszenie. Przy ogłoszeniu przez eBGP własny ASN jest dopisywany do ścieżki, co pomaga wykrywać pętle. Krótsza ścieżka bywa preferowana, ale polityka może wybrać inną trasę.

##### MED (Multi-Exit Discriminator) <a id="sec-8-3-6-3"></a>

MED jest wskazówką dla sąsiedniego AS dotyczącą preferowanego punktu wejścia; niższa wartość jest zwykle preferowana. Typowo porównuje się go dla tras otrzymanych od tego samego sąsiedniego AS, lecz szczegóły zależą od polityki i implementacji.

##### BGP Community <a id="sec-8-3-6-4"></a>

Community to etykieta przypisana do trasy, używana przez politykę operatora do grupowego filtrowania lub zmiany preferencji. Standardowa community ma 32 bity. Sama etykieta nie zmienia trasy, jeśli polityka nie zawiera reguły, która ją interpretuje.

##### Bogony <a id="sec-8-3-6-5"></a>

*Bogon* to potoczne określenie nieprzydzielonego, zarezerwowanego albo nieprawidłowego prefiksu IP lub ASN. Filtry należy opierać na aktualnych rejestrach i aktualizować, bo przydziały zmieniają się.

##### ACL i filtry tras <a id="sec-8-3-6-6"></a>

**ACL** (*Access Control List*) filtruje ruch lub — zależnie od producenta — uczestniczy w polityce routingu. W BGP używa się także prefix-list, filtrów AS_PATH i polityk community. Reguły powinny jawnie określać, jakie prefiksy są przyjmowane od sąsiada i ogłaszane dalej. Zagadnienie filtrowania ruchu szerzej omawia [sekcja o zaporach](#sec-11-2).

##### RPKI i walidacja pochodzenia prefiksu <a id="sec-8-3-6-7"></a>

**RPKI** (*Resource Public Key Infrastructure*) wspiera walidację pochodzenia prefiksu BGP: porównuje ASN nadawcy i długość prefiksu z ROA. Wynik może być `Valid`, `Invalid` albo `NotFound`. RPKI Origin Validation nie weryfikuje całej ścieżki AS_PATH; decyzja o postępowaniu z trasą `Invalid` należy do polityki operatora.

##### ASPA <a id="sec-8-3-6-8"></a>

**ASPA** (*Autonomous System Provider Authorization*) jest mechanizmem RPKI, w którym posiadacz ASN wskazuje uprawnionych dostawców tranzytu. Może pomagać w wykrywaniu błędnych relacji w AS_PATH i wycieków tras. Według stanu na 5 grudnia 2026 r. profil ASPA i procedury walidacji opisują wersje 32 dokumentów Internet-Draft IETF, a nie opublikowane RFC; ich status może się zmienić.

#### Materiał do samodzielnego przygotowania <a id="sec-8-3-7"></a>

> [!IMPORTANT]
> **MATERIAŁ DO SAMODZIELNEGO PRZYGOTOWANIA** — prowadzący prosił o przeczytanie o obszarach OSPF, a następnie o przygotowanie pojęć związanych z BGP: eBGP i iBGP, ASN publiczne i prywatne, Local Preference, AS_PATH, MED, bogony, ACL, community, sąsiad BGP, RPKI i ASPA. Poniższe wyjaśnienia rozwijają każde z tych haseł; ASPA opisano zgodnie z bieżącym statusem dokumentów IETF.

| Pytanie do powtórki                                                                   | Krótka odpowiedź                                                                                                                                                                             | Gdzie szukać wyjaśnienia                                                                                                     |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Co robi MPLS VPLS?                                                                    | VPLS przenosi usługę Ethernet L2 między lokalizacjami przez sieć operatora MPLS; emuluje wspólny segment L2.                                                                                 | [§8.4](#sec-8-4)                                                                          |
| Jak odróżnić publiczne i lokalne adresy IPv6?                                         | GUA z `2000::/3` są globalnymi adresami unicast; ULA z `fc00::/7` służą do lokalnej komunikacji i nie są przeznaczone do publicznego routingu. Link-local `fe80::/10` działa tylko na łączu. | [§6.5](#sec-6-5)                                                                        |
| Czym różnią się publiczne i prywatne ASN?                                             | Publiczny ASN jest przydzielony do globalnego routingu; zakresy prywatne są do użycia lokalnego i wymagają uzgodnienia przed ogłaszaniem przez operatora.                                    | [§8.3.5.2–8.3.5.4](#sec-8-3-5-2)                                                                   |
| Czym są BR, ABR, DR i BDR?                                                            | BR ma interfejs w Area 0; ABR łączy Area 0 z innym obszarem; DR koordynuje wymianę na sieci wielodostępowej, a BDR może go zastąpić.                                                         | [§8.3.3](#sec-8-3-3)                                                                           |
| Czym różnią się EGP i eBGP?                                                           | EGP może oznaczać kategorię protokołów między AS albo historyczny protokół EGP; eBGP jest sesją współczesnego BGP między różnymi AS.                                                         | [§8.3.5.5](#sec-8-3-5-5)                                                                                                 |
| Czy RT1 może mieć bezpośrednią sesję OSPF z RT5 przez RT3?                            | Nie przez zwykły routing L3. Może poznać trasę przez RT3; VPLS może umożliwić wspólny L2 i bezpośrednią przyległość po spełnieniu wymagań OSPF.                                              | [§8.3.4](#sec-8-3-4) i [topologia z §8.1.1](#sec-8-1-1) |
| Co oznaczają LOCAL_PREF, AS_PATH, MED, bogony, ACL, community, neighbor, RPKI i ASPA? | Każdy z tych terminów ma własną podsekcję z definicją i znaczeniem w polityce BGP.                                                                                                           | [§8.3.5–8.3.6](#sec-8-3-6)                                                                     |

##### BGP w praktyce operatorskiej: sesja, prefiksy i polityka <a id="sec-8-3-7-1"></a>

Na wykładzie 5 prowadzący wrócił do BGP i zbudował przykład dwóch systemów autonomicznych połączonych bezpośrednio. Z rozmowy wynikały trzy główne cele: rozumieć, czym jest prefiks, zestawić sąsiedztwo eBGP oraz zdecydować, jakie trasy wolno przyjąć i rozgłaszać. Szczegóły poleceń zależą od producenta; przykład poniżej opisuje logikę, a nie gotową konfigurację konkretnego routera.

**Prefiks** to adres sieci wraz z długością prefiksu, np. `203.0.113.0/24`. W BGP rozgłasza się osiągalność prefiksów wraz z atrybutami i polityką. Prefiks nie jest pojedynczym adresem hosta; `203.0.113.7/32` jest natomiast trasą hostową. Przestrzeń `203.0.113.0/24` jest zarezerwowana do dokumentacji i służy wyłącznie w przykładzie, nie do publicznego ogłaszania.

##### Logika zestawienia eBGP

Do zestawienia sąsiedztwa potrzebne są: działająca łączność IP między routerami, poprawnie wskazany lokalny i zdalny ASN, adres sąsiada, identyfikator BGP oraz zgodne parametry sesji. Standardowa sesja BGP działa przez TCP na porcie 179. BGP nie wymaga, aby numery ASN były różne od adresów IP ani nie wyznacza adresacji łącza; to administrator planuje tę podsieć osobno. RFC opisuje protokół i wymianę tras, a szczegóły CLI zależą od systemu routera ([RFC 4271](https://www.rfc-editor.org/rfc/rfc4271.html), uzupełniony m.in. przez [RFC 6286](https://www.rfc-editor.org/rfc/rfc6286.html)).

**Diagram 8.3.7-A — Zestawianie sesji eBGP przez TCP/179.** <a id="fig-diagram-8-3-7-a-zestawianie-sesji-ebgp-przez-tcp-179"></a>

```mermaid
sequenceDiagram
    participant R12 as Router AS 64520
    participant R13 as Router AS 64530
    R12->>R13: TCP SYN do portu 179
    R13-->>R12: TCP SYN-ACK
    R12->>R13: BGP OPEN (ASN i BGP Identifier)
    R13-->>R12: BGP OPEN
    R12->>R13: KEEPALIVE
    R13-->>R12: KEEPALIVE
    R12->>R13: UPDATE: dozwolone prefiksy i atrybuty
    R13-->>R12: UPDATE: dozwolone prefiksy i atrybuty
```

Adresy `192.0.2.0/24` i `198.51.100.0/24` są również blokami dokumentacyjnymi. W przykładzie laboratoryjnym można umownie użyć `192.0.2.1/30` i `192.0.2.2/30` na łączu tranzytowym oraz ASN z zakresów prywatnych. Przed ogłoszeniem tras do publicznego Internetu operator musi dysponować właściwym ASN i uprawnieniem do ogłaszania danego prefiksu; wartości dokumentacyjne i prywatne nie są do tego przeznaczone.

Router ID jest 32-bitowym identyfikatorem BGP w postaci IPv4. Wybiera się go stabilnie i unikalnie w danym AS; adres musi być skonfigurowany lub wybrany zgodnie z implementacją. Nie jest to adres, do którego BGP wysyła pakiety sesji, ani substytut adresu sąsiada. Wymóg unikalności AS-wide opisuje [RFC 6286](https://www.rfc-editor.org/rfc/rfc6286.html). Wybór „pierwszego adresu z przydzielonego bloku” jest konwencją administracyjną, a nie ogólną regułą protokołu.

##### Import i eksport tras

Politykę należy projektować jako dwa jawne kierunki:

| Kierunek | Pytanie kontrolne          | Przykład bezpiecznej zasady                                                                               |
| -------- | -------------------------- | --------------------------------------------------------------------------------------------------------- |
| Import   | Co przyjmujemy od sąsiada? | Przyjmij wyłącznie uzgodnione prefiksy, sprawdź długość, ASN pochodzenia i stan walidacji.                |
| Eksport  | Co ogłaszamy sąsiadowi?    | Ogłaszaj wyłącznie własne, zatwierdzone prefiksy oraz te, których dalsze ogłaszanie jest dozwolone umową. |

Warto oprzeć się na zasadzie **deny by default**: najpierw odrzucać wszystko, a następnie dopuścić wymagane prefiksy. [RFC 8212](https://www.rfc-editor.org/rfc/rfc8212.html) określa zachowanie eBGP bez skonfigurowanej polityki eksportu i importu: brak polityki nie powinien oznaczać automatycznego przyjęcia lub rozgłaszania tras. Konkretne zachowanie urządzenia sprawdza się w dokumentacji i konfiguracji. Dlatego nie należy zakładać, że router „rozgłosi wszystko, co ma w tablicy”; zwykle wymagane są jawne reguły origination/redystrybucji oraz polityka sąsiada.

Praktyczna kolejność kontroli dla nowej sesji:

1. Sprawdź stan interfejsu i osiągalność adresu sąsiada (`ping`, tablica sąsiadów L2 oraz trasa do peer-a).
2. Sprawdź, czy TCP/179 jest osiągalny i czy ACL/firewall nie blokuje sesji.
3. Porównaj lokalny ASN, oczekiwany zdalny ASN, adresy peerów i parametry sesji.
4. Sprawdź stan FSM sąsiada i przyczynę ostatniego resetu; sama obecność sąsiada w konfiguracji nie dowodzi, że sesja działa.
5. Zweryfikuj listy tras odebranych, zaakceptowanych, wybranych do RIB i faktycznie wysłanych. Te zbiory mogą się różnić.
6. Sprawdź trasę zwrotną oraz filtry po obu stronach.

##### Wybór operatora i znaczenie atrybutów

Jeśli AS ma połączenie z kilkoma operatorami, może otrzymać kilka dróg do tego samego prefiksu. BGP wybiera trasę według atrybutów i lokalnej polityki. `LOCAL_PREF` pozwala własnemu AS wskazać preferowany kierunek wyjścia; wyższa wartość jest zwykle preferowana. `AS_PATH` pomaga wykrywać pętle i opisywać drogę między AS; krótsza ścieżka nie zawsze wygra z innymi regułami polityki. `MED` może sugerować sąsiedniemu AS, którym punktem wejścia ma kierować ruch; zwykle niższa wartość jest preferowana, ale porównanie może zależeć od konfiguracji. Nazwy komend oraz kolejność dodatkowych reguł wyboru różnią się między vendorami.

**Pełna tablica (full table/full feed)** to zbiór tras BGP otrzymywany od operatora, obejmujący dużą część publicznej tablicy routingu. Klient może kupować pełny feed, korzystać z trasy domyślnej albo przyjmować ograniczony zestaw tras. Wybór zależy od liczby łączy, pamięci i mocy routera, modelu umowy, potrzeb doboru ruchu oraz polityki. Sama liczba prefiksów stale się zmienia; nie należy utrwalać wartości z wypowiedzi wykładowej jako stałej. Umowy i stawki za przepustowość zależą od rynku i nie są parametrem protokołu BGP.

| Model informacji od operatora | Co otrzymuje klient                                     | Typowy skutek                                                                                  |
| ----------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Trasa domyślna                | `0.0.0.0/0` i ewentualnie `::/0`                        | Prosty wybór wyjścia; ograniczona kontrola nad wyborem operatora dla poszczególnych prefiksów. |
| Ograniczony zestaw            | Wybrane trasy, np. własne prefiksy operatora i klientów | Mniejsza tablica; wybór tylko spośród dostarczonych dróg.                                      |
| Full feed                     | Szeroki zestaw tras globalnych                          | Większa kontrola nad wyborem, większe wymagania pamięciowe i operacyjne.                       |

##### RPKI, wycieki tras i granice zabezpieczeń

RPKI Origin Validation sprawdza, czy origin ASN i długość ogłaszanego prefiksu zgadzają się z ROA. `Valid` oznacza zgodność z co najmniej jednym VRP; `Invalid` oznacza pokrycie prefiksu przez ROA bez zgodnego originu/długości; `NotFound` oznacza brak pasującej informacji. Walidacja pochodzenia nie dowodzi, że cały `AS_PATH` jest prawdziwy. Zastosowanie wyniku (np. odrzucenie `Invalid`) jest decyzją lokalnej polityki. Zasady te opisują [RFC 6811](https://www.rfc-editor.org/rfc/rfc6811.html) wraz z aktualizacjami [RFC 8481](https://www.rfc-editor.org/rfc/rfc8481.html) i [RFC 8893](https://www.rfc-editor.org/rfc/rfc8893.html).

**Hijacking** polega na nieuprawnionym lub błędnym ogłaszaniu cudzego prefiksu. **Route leak** to niezamierzone rozprzestrzenienie tras poza zamierzony zakres relacji tranzytowych. Skutkiem może być przejęcie części ruchu, jego blackholing albo przeciążenie. Filtrowanie prefiksów, kontrola AS_PATH, limity liczby tras, polityka relacji klient–dostawca–peer oraz walidacja RPKI ograniczają ryzyko, lecz żaden pojedynczy mechanizm nie gwarantuje prawidłowości całej ścieżki. ASPA ma wspierać kontrolę relacji dostawców, lecz w chwili opracowania pozostaje przedmiotem standaryzacji IETF; nie należy nazywać go uniwersalnym certyfikatem całej trasy.

##### Wnioski z wykładu i doprecyzowanie techniczne

Na tablicy prowadzący budował prostą sesję AS12–AS13, pytał o prefiksy, publiczne i prywatne adresowanie, RPKI/ASPA oraz o TCP/179. Późniejsze przykłady obejmowały kilka sąsiedztw, polityki wejściowe/wyjściowe, `LOCAL_PREF`, `AS_PATH`, `MED`, community i pełną tablicę od operatora. Zachowano sens tych przykładów, a nieczytelne fragmenty liczbowe i poleceń nie są odtwarzane jako konfiguracja produkcyjna.

Doprecyzowania względem skrótów z automatycznej transkrypcji:

- ASN identyfikuje system autonomiczny, nie każdego routera ani pojedynczego operatora jako urządzenie. Jeden podmiot może używać wielu routerów w tym samym AS.
- Publiczny prefiks powinien być ogłaszany tylko przez uprawniony podmiot; adres prywatny RFC 1918 nie staje się publicznie osiągalny przez samo ogłoszenie BGP.
- Sesja BGP może działać między bezpośrednio osiągalnymi sąsiadami IP; wieloskok eBGP wymaga dodatkowej osiągalności i konfiguracji.
- Routery nie wymieniają automatycznie „wszystkich adresów z interfejsów”. Sposób wprowadzenia prefiksu do BGP i filtry muszą być jawnie skonfigurowane.
- Zestawienie TCP/179 jest konieczne dla zwykłej sesji BGP, ale samo nie oznacza, że prefiksy są zaakceptowane lub zainstalowane.

Źródła do tego uzupełnienia: [RFC 4271 – BGP-4](https://www.rfc-editor.org/rfc/rfc4271.html), [RFC 8212 – domyślna polityka eBGP](https://www.rfc-editor.org/rfc/rfc8212.html), [RFC 6286 – unikalność BGP Identifier](https://www.rfc-editor.org/rfc/rfc6286.html), [RFC 6811 – walidacja pochodzenia prefiksu](https://www.rfc-editor.org/rfc/rfc6811.html), [rejestr IANA numerów AS](https://www.iana.org/assignments/as-numbers/as-numbers.xhtml).

##### Schematy topologii BGP z tablicy: kolejne etapy <a id="sec-8-3-7-2"></a>

Materiał BGP z wykładu przedstawiają cztery nazwane warianty źródłowe: **S2 — Szkielet domen AS**, **S3 — Parametry sesji BGP**, **S4 — Rozgałęzienia dostępowe** oraz **S5 — Końcowa topologia i polityki BGP**. Są to kolejne rozwinięcia jednego rysunku, a nie cztery niezależne, kompletne topologie. Schemat źródłowy S1 pokazuje hierarchię IANA–RIR–LIR i został objaśniony w [sekcji o przydziale zasobów](#sec-1-3-1).

Poniżej umieszczono również pięć schematów źródłowych S1–S5 z materiału `ADD3`, wbudowanych bezpośrednio w ten plik Markdown. Każdy ma nazwę objaśniającą; tekst obok tłumaczy jego elementy, ograniczenia i etykiety wymagające ostrożności.

**Schemat źródłowy S2 — Szkielet domen AS i przełącznik warstwy drugiej.** <a id="fig-schemat-r-d-owy-s2-szkielet-domen-as-i-prze-cznik-warstwy-drugiej"></a> Rysunek wprowadza węzły AS12–AS18, przełącznik SW i przykładowe prefiksy. Poszczególne AS są odrębnymi domenami routingu; SW jest elementem warstwy 2 i sam nie jest routerem BGP. Połączenie routerów przez wspólny przełącznik nie dowodzi, że mają one wspólną podsieć IP ani że każda para zestawia sesję BGP. Potrzebne są osobne informacje o VLAN-ach, adresacji końców i konfiguracji sąsiadów. Prefiksy wpisane w obraz są tylko przykładami z tablicy, a nie dowodem ich przydziału lub własności.


<p align="center"><img alt="Schemat źródłowy S2: szkielet AS12–AS18 i przełączanie L2" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMTIwIDY2MCIgd2lkdGg9IjExMjAiIGhlaWdodD0iNjYwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGUyIGRlc2MyIj4KICA8dGl0bGUgaWQ9InRpdGxlMiI+U3praWVsZXQgdG9wb2xvZ2lpIEFTMTLigJNBUzE4IGkgU1c8L3RpdGxlPgogIDxkZXNjIGlkPSJkZXNjMiI+QmF6b3d5IHVrxYJhZCB3xJl6xYLDs3cgQVMxMiwgQVMxMywgU1csIEFTMTUsIEFTMTYsIEFTMTQsIEFTMTcgaSBBUzE4IHogcHJlZmlrc2FtaSAxMi4wLjAuMC8yNCwgMTMuMC4wLjAvMjQgb3JheiAxOC4wLjAuMC8yNC48L2Rlc2M+CiAgPGRlZnM+CiAgICA8c3R5bGU+CiAgICAgIC5iZyB7IGZpbGw6ICNmZmZmZmY7IH0KICAgICAgLmFzLWJveCB7IGZpbGw6ICNlOGYyZmM7IHN0cm9rZTogIzBiNjNjZTsgc3Ryb2tlLXdpZHRoOiAyLjM7IHJ4OiA4OyB9CiAgICAgIC5hcy10ZXh0IHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDIxcHg7IGZvbnQtd2VpZ2h0OiA1MDA7IGZpbGw6ICMxZDRlZDg7IHRleHQtYW5jaG9yOiBtaWRkbGU7IGRvbWluYW50LWJhc2VsaW5lOiBjZW50cmFsOyB9CiAgICAgIC5zdy1ib3ggeyBmaWxsOiAjZmVmMWUxOyBzdHJva2U6ICNlYTU4MGM7IHN0cm9rZS13aWR0aDogMi4yOyByeDogNzsgfQogICAgICAuc3ctdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAyMHB4OyBmb250LXdlaWdodDogNTAwOyBmaWxsOiAjYzI0MTBjOyB0ZXh0LWFuY2hvcjogbWlkZGxlOyBkb21pbmFudC1iYXNlbGluZTogY2VudHJhbDsgfQogICAgICAubGluayB7IHN0cm9rZTogIzMzNDE1NTsgc3Ryb2tlLXdpZHRoOiAyLjI7IGZpbGw6IG5vbmU7IH0KICAgICAgLmlwLWxhYmVsIHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDE1cHg7IGZpbGw6ICMxZTI5M2I7IH0KICAgIDwvc3R5bGU+CiAgPC9kZWZzPgogIDxyZWN0IGNsYXNzPSJiZyIgeD0iMCIgeT0iMCIgd2lkdGg9IjExMjAiIGhlaWdodD0iNjYwIiAvPgoKICAKICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjE3NSIgeTE9IjIwNSIgeDI9IjI5MCIgeTI9IjI5MCIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjE5NSIgeTE9IjQ0MCIgeDI9IjI5MCIgeTI9IjM0MCIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjM5MCIgeTE9IjI4NSIgeDI9IjUwMCIgeTI9IjE2NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjM5MCIgeTE9IjM0NSIgeDI9IjUyMCIgeTI9IjQ4MCIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjYyMCIgeTE9IjE0NSIgeDI9IjcxMCIgeTI9IjE0NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjY0MCIgeTE9IjUwNSIgeDI9Ijc0MCIgeTI9IjUwNSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjgzMCIgeTE9IjE3NSIgeDI9IjkyMCIgeTI9IjI5NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9Ijg2MCIgeTE9IjQ4NSIgeDI9IjkyMCIgeTI9IjM2NSIgLz4KCiAgCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iNzUiIHk9IjExMCIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iMTM1IiB5PSIxNTciPkFTMTI8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJhcy1ib3giIHg9Ijc1IiB5PSI0MDAiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjEzNSIgeT0iNDQ3Ij5BUzEzPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0ic3ctYm94IiB4PSIyOTAiIHk9IjI2NSIgd2lkdGg9IjEwMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0ic3ctdGV4dCIgeD0iMzQwIiB5PSIzMTIiPlNXPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI1MDAiIHk9Ijk4IiB3aWR0aD0iMTIwIiBoZWlnaHQ9Ijk1IiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSI1NjAiIHk9IjE0NSI+QVMxNTwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iNzEwIiB5PSI5OCIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iNzcwIiB5PSIxNDUiPkFTMTY8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJhcy1ib3giIHg9IjUyMCIgeT0iNDU4IiB3aWR0aD0iMTIwIiBoZWlnaHQ9Ijk1IiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSI1ODAiIHk9IjUwNSI+QVMxNDwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iNzQwIiB5PSI0NTgiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjgwMCIgeT0iNTA1Ij5BUzE3PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI5MjAiIHk9IjI3NSIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iOTgwIiB5PSIzMjIiPkFTMTg8L3RleHQ+CgogIAogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iMTM1IiB5PSI5MiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTIuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIxMzUiIHk9IjUyMiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTMuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSI5ODAiIHk9IjM5NiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTguMC4wLjAvMjQ8L3RleHQ+Cjwvc3ZnPg==" /></p>

**Schemat źródłowy S3 — Parametry sesji BGP i sąsiada.** <a id="fig-schemat-r-d-owy-s3-parametry-sesji-bgp-i-s-siada"></a> Na topologię nałożono pola Router ID, LOCAL AS, REMOTE AS, LOCAL IP i REMOTE IP oraz przykłady adresów łącza `/30`. Pola należy odczytywać z perspektywy konkretnego routera: jego lokalny adres i ASN są „LOCAL”, a wartości sąsiada — „REMOTE”; po drugiej stronie role te się odwracają. Router ID identyfikuje uczestnika protokołu, ale nie jest adresem peer-a, na który zestawia się TCP/179. Para `1.0.0.1/30`–`1.0.0.2/30` oraz para `2.0.0.1/30`–`2.0.0.2/30` są matematycznie spójne jako końce dwóch podsieci `/30`, lecz nie należy kopiować tych publicznych zakresów do własnego planu adresacji.


<p align="center"><img alt="Schemat źródłowy S3: topologia i parametry sesji BGP" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMzIwIDc0MCIgd2lkdGg9IjEzMjAiIGhlaWdodD0iNzQwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGUzIGRlc2MzIj4KICA8dGl0bGUgaWQ9InRpdGxlMyI+VG9wb2xvZ2lhIEFTMTLigJNBUzE4IHogcGFyYW1ldHJhbWkgc2VzamkgQkdQPC90aXRsZT4KICA8ZGVzYyBpZD0iZGVzYzMiPlNjaGVtYXQgeiB0YWJsaWN5IHphd2llcmFqxIVjeSB3xJl6xYJ5IEFTMTLigJNBUzE4LCBTVywgVjEwMCwgYWRyZXN5IC8zMCBpIC8yNCBvcmF6IHJhbWtpIFJUIElEIC8gTE9DQUwgQVMgLyBSRU1PVEUgQVMgLyBMT0NBTCBJUCAvIFJFTU9URSBJUC48L2Rlc2M+CiAgPGRlZnM+CiAgICA8c3R5bGU+CiAgICAgIC5iZyB7IGZpbGw6ICNmZmZmZmY7IH0KICAgICAgLmFzLWJveCB7IGZpbGw6ICNlOGYyZmM7IHN0cm9rZTogIzBiNjNjZTsgc3Ryb2tlLXdpZHRoOiAyLjM7IHJ4OiA4OyB9CiAgICAgIC5hcy10ZXh0IHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDIxcHg7IGZvbnQtd2VpZ2h0OiA1MDA7IGZpbGw6ICMxZDRlZDg7IHRleHQtYW5jaG9yOiBtaWRkbGU7IGRvbWluYW50LWJhc2VsaW5lOiBjZW50cmFsOyB9CiAgICAgIC5zdy1ib3ggeyBmaWxsOiAjZmVmMWUxOyBzdHJva2U6ICNlYTU4MGM7IHN0cm9rZS13aWR0aDogMi4yOyByeDogNzsgfQogICAgICAuc3ctdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAyMHB4OyBmb250LXdlaWdodDogNTAwOyBmaWxsOiAjYzI0MTBjOyB0ZXh0LWFuY2hvcjogbWlkZGxlOyBkb21pbmFudC1iYXNlbGluZTogY2VudHJhbDsgfQogICAgICAuY2ZnLWJveCB7IGZpbGw6ICNmNGY2Zjk7IHN0cm9rZTogIzk0YTNiODsgc3Ryb2tlLXdpZHRoOiAxLjI7IHJ4OiA1OyB9CiAgICAgIC5jZmctdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBDb25zb2xhcywgbW9ub3NwYWNlOyBmb250LXNpemU6IDEzcHg7IGZpbGw6ICMxZTI5M2I7IH0KICAgICAgLmxpbmsgeyBzdHJva2U6ICMzMzQxNTU7IHN0cm9rZS13aWR0aDogMi4yOyBmaWxsOiBub25lOyB9CiAgICAgIC5pcC1sYWJlbCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAxNC41cHg7IGZpbGw6ICMxZTI5M2I7IH0KICAgICAgLnZsYW4tbGFiZWwgeyBmb250LWZhbWlseTogIlNlZ29lIFVJIiwgQXJpYWwsIHNhbnMtc2VyaWY7IGZvbnQtc2l6ZTogMTMuNXB4OyBmaWxsOiAjMzM0MTU1OyB9CiAgICA8L3N0eWxlPgogIDwvZGVmcz4KICA8cmVjdCBjbGFzcz0iYmciIHg9IjAiIHk9IjAiIHdpZHRoPSIxMzIwIiBoZWlnaHQ9Ijc0MCIgLz4KCiAgCiAgPHJlY3QgY2xhc3M9ImNmZy1ib3giIHg9IjI0IiB5PSIxODUiIHdpZHRoPSIxODUiIGhlaWdodD0iMTIyIiAvPgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMzQiIHk9IjIwOCI+UlQgSUQ6IDEyLjAuMC4xPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMzQiIHk9IjIyOCI+TE9DQUwgQVM6IDEyPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMzQiIHk9IjI0OCI+UkVNT1RFIEFTOiAxMzwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjM0IiB5PSIyNjgiPkxPQ0FMIElQOiAxLjAuMC4xPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMzQiIHk9IjI4OCI+UkVNT1RFIElQOiAxLjAuMC4yPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iY2ZnLWJveCIgeD0iMjQiIHk9IjQ1NSIgd2lkdGg9IjE4NSIgaGVpZ2h0PSIxMjIiIC8+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iNDc4Ij5SVCBJRDogMTMuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iNDk4Ij5MT0NBTCBBUzogMTM8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iNTE4Ij5SRU1PVEUgQVM6IDEyPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMzQiIHk9IjUzOCI+TE9DQUwgSVA6IDEuMC4wLjI8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iNTU4Ij5SRU1PVEUgSVA6IDEuMC4wLjE8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJjZmctYm94IiB4PSI1MjUiIHk9IjI4IiB3aWR0aD0iMTg1IiBoZWlnaHQ9IjEyMiIgLz4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjUzNSIgeT0iNTEiPlJUIElEOiAxNS4wLjAuMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjUzNSIgeT0iNzEiPkxPQ0FMIEFTOiAxNTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjUzNSIgeT0iOTEiPlJFTU9URSBBUzogMTY8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI1MzUiIHk9IjExMSI+TE9DQUwgSVA6IDIuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI1MzUiIHk9IjEzMSI+UkVNT1RFIElQOiAyLjAuMC4yPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iY2ZnLWJveCIgeD0iOTU1IiB5PSIyOCIgd2lkdGg9IjE4NSIgaGVpZ2h0PSIxMjIiIC8+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5NjUiIHk9IjUxIj5SVCBJRDogMTYuMC4wLjA8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5NjUiIHk9IjcxIj5MT0NBTCBBUzogMTY8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5NjUiIHk9IjkxIj5SRU1PVEUgQVM6IDE1PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iOTY1IiB5PSIxMTEiPkxPQ0FMIElQOiAyLjAuMC4yPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iOTY1IiB5PSIxMzEiPlJFTU9URSBJUDogMi4wLjAuMTwvdGV4dD4KCiAgCiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIzMzUiIHkxPSIyODUiIHgyPSI0NjUiIHkyPSIzOTUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIzNTUiIHkxPSI1MTUiIHgyPSI0NjUiIHkyPSI0NDUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI1NjUiIHkxPSIzOTAiIHgyPSI2NzUiIHkyPSIyNTUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI1NjUiIHkxPSI0NTAiIHgyPSI2OTUiIHkyPSI1NzUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI3OTUiIHkxPSIyMjUiIHgyPSI5MDAiIHkyPSIyMjUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI4MTUiIHkxPSI1OTUiIHgyPSI5MjUiIHkyPSI1OTUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIxMDIwIiB5MT0iMjU1IiB4Mj0iMTExNSIgeTI9IjM5NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjEwNDUiIHkxPSI1NzUiIHgyPSIxMTE1IiB5Mj0iNDY1IiAvPgoKICAKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSIyMzUiIHk9IjE5MCIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iMjk1IiB5PSIyMzciPkFTMTI8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJhcy1ib3giIHg9IjIzNSIgeT0iNDY1IiB3aWR0aD0iMTIwIiBoZWlnaHQ9Ijk1IiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSIyOTUiIHk9IjUxMiI+QVMxMzwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9InN3LWJveCIgeD0iNDY1IiB5PSIzNzUiIHdpZHRoPSIxMDAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9InN3LXRleHQiIHg9IjUxNSIgeT0iNDIyIj5TVzwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iNjc1IiB5PSIxNzgiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjczNSIgeT0iMjI1Ij5BUzE1PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI5MDAiIHk9IjE3OCIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iOTYwIiB5PSIyMjUiPkFTMTY8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJhcy1ib3giIHg9IjY5NSIgeT0iNTQ4IiB3aWR0aD0iMTIwIiBoZWlnaHQ9Ijk1IiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSI3NTUiIHk9IjU5NSI+QVMxNDwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iOTI1IiB5PSI1NDgiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9Ijk4NSIgeT0iNTk1Ij5BUzE3PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSIxMTE1IiB5PSIzODIiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjExNzUiIHk9IjQyOSI+QVMxODwvdGV4dD4KCiAgCiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIyOTUiIHk9IjE3MiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTIuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIzMjUiIHk9IjMzMiI+MS4wLjAuMS8zMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0idmxhbi1sYWJlbCIgeD0iNDI0IiB5PSI0MTUiPlYxMDA8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIyOTUiIHk9IjQ0OCIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MS4wLjAuMi8zMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjI5NSIgeT0iNTg2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj4xMy4wLjAuMC8yNDwvdGV4dD4KCiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSI3MzUiIHk9IjE2MiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTUuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSI3NTUiIHk9IjI5OCI+Mi4wLjAuMS8zMDwvdGV4dD4KCiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSI5NjAiIHk9IjE2MiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTYuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSI5MjAiIHk9IjI5OCI+Mi4wLjAuMi8zMDwvdGV4dD4KCiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIxMTc1IiB5PSI1MDIiIHRleHQtYW5jaG9yPSJtaWRkbGUiPjE4LjAuMC4wLzI0PC90ZXh0Pgo8L3N2Zz4=" /></p>

**Schemat źródłowy S4 — Rozgałęzienia dostępowe AS12 i AS18.** <a id="fig-schemat-r-d-owy-s4-rozga-zienia-dost-powe-as12-i-as18"></a> Rysunek dodaje przełączniki i segmenty za routerami, w tym gałęzie VLAN 129 i VLAN 130 przy AS18. Ilustruje relację router brzegowy → przełącznik dostępowy → sieć końcowa. Hosty z tych sieci używają bramy L3; nie zestawiają sesji BGP. Zapisane adresy `/29` trzeba jednak sprawdzić: `18.0.0.2/29` leży w `18.0.0.0/29`, a `18.0.0.129/29` w `18.0.0.128/29`, więc nie tworzą tej samej podsieci i drugi adres nie jest zwykłą bramą pierwszego. Zachowujemy więc sens topologii, ale nie traktujemy jej adresów jako gotowego planu.


<p align="center"><img alt="Schemat źródłowy S4: przełączniki dostępowe i sieci końcowe AS12 oraz AS18" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNTIwIDgyMCIgd2lkdGg9IjE1MjAiIGhlaWdodD0iODIwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGU0IGRlc2M0Ij4KICA8dGl0bGUgaWQ9InRpdGxlNCI+VG9wb2xvZ2lhIEFTMTLigJNBUzE4IHogb2RnYcWCxJl6aWVuaWFtaSBTVyBwcnp5IEFTMTIgaSBBUzE4PC90aXRsZT4KICA8ZGVzYyBpZD0iZGVzYzQiPlNjaGVtYXQgeiB0YWJsaWN5IG9iZWptdWrEhWN5IHfEmXrFgnkgQVMxMuKAk0FTMTgsIGfFgsOzd255IFNXIG9yYXogb2RnYcWCxJl6aWVuaWEgeiBkb2RhdGtvd3ltaSBTVyBwcnp5IEFTMTIgaSBBUzE4IHdyYXogeiBwb2RzaWVjaWFtaSAxOC4wLjAuMi8yOSwgMTguMC4wLjMvMjksIDE4LjAuMC4xMjkvMjkgaSB3xJl6xYJhbWkgMTMwLCAxMzEuPC9kZXNjPgogIDxkZWZzPgogICAgPHN0eWxlPgogICAgICAuYmcgeyBmaWxsOiAjZmZmZmZmOyB9CiAgICAgIC5hcy1ib3ggeyBmaWxsOiAjZThmMmZjOyBzdHJva2U6ICMwYjYzY2U7IHN0cm9rZS13aWR0aDogMi4zOyByeDogODsgfQogICAgICAuYXMtdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAyMXB4OyBmb250LXdlaWdodDogNTAwOyBmaWxsOiAjMWQ0ZWQ4OyB0ZXh0LWFuY2hvcjogbWlkZGxlOyBkb21pbmFudC1iYXNlbGluZTogY2VudHJhbDsgfQogICAgICAuc3ctYm94IHsgZmlsbDogI2ZlZjFlMTsgc3Ryb2tlOiAjZWE1ODBjOyBzdHJva2Utd2lkdGg6IDIuMjsgcng6IDc7IH0KICAgICAgLnN3LXRleHQgeyBmb250LWZhbWlseTogIlNlZ29lIFVJIiwgQXJpYWwsIHNhbnMtc2VyaWY7IGZvbnQtc2l6ZTogMTZweDsgZm9udC13ZWlnaHQ6IDUwMDsgZmlsbDogI2MyNDEwYzsgdGV4dC1hbmNob3I6IG1pZGRsZTsgZG9taW5hbnQtYmFzZWxpbmU6IGNlbnRyYWw7IH0KICAgICAgLnN3LW1haW4tdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAyMHB4OyBmb250LXdlaWdodDogNTAwOyBmaWxsOiAjYzI0MTBjOyB0ZXh0LWFuY2hvcjogbWlkZGxlOyBkb21pbmFudC1iYXNlbGluZTogY2VudHJhbDsgfQogICAgICAuaG9zdC1ib3ggeyBmaWxsOiAjZjFmOGU5OyBzdHJva2U6ICMzZjYyMTI7IHN0cm9rZS13aWR0aDogMjsgcng6IDQ7IH0KICAgICAgLm5vZGUtcHVycGxlIHsgZmlsbDogI2YzZThmZjsgc3Ryb2tlOiAjN2UyMmNlOyBzdHJva2Utd2lkdGg6IDI7IHJ4OiA0OyB9CiAgICAgIC5ub2RlLXB1cnBsZS10ZXh0IHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDE1cHg7IGZvbnQtd2VpZ2h0OiA1MDA7IGZpbGw6ICM2YjIxYTg7IHRleHQtYW5jaG9yOiBtaWRkbGU7IGRvbWluYW50LWJhc2VsaW5lOiBjZW50cmFsOyB9CiAgICAgIC5jZmctYm94IHsgZmlsbDogI2Y0ZjZmOTsgc3Ryb2tlOiAjOTRhM2I4OyBzdHJva2Utd2lkdGg6IDEuMjsgcng6IDU7IH0KICAgICAgLmNmZy10ZXh0IHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIENvbnNvbGFzLCBtb25vc3BhY2U7IGZvbnQtc2l6ZTogMTNweDsgZmlsbDogIzFlMjkzYjsgfQogICAgICAubGluayB7IHN0cm9rZTogIzMzNDE1NTsgc3Ryb2tlLXdpZHRoOiAyLjI7IGZpbGw6IG5vbmU7IH0KICAgICAgLmlwLWxhYmVsIHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDE0LjVweDsgZmlsbDogIzFlMjkzYjsgfQogICAgICAudmxhbi1sYWJlbCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAxMy41cHg7IGZpbGw6ICMzMzQxNTU7IH0KICAgIDwvc3R5bGU+CiAgPC9kZWZzPgogIDxyZWN0IGNsYXNzPSJiZyIgeD0iMCIgeT0iMCIgd2lkdGg9IjE1MjAiIGhlaWdodD0iODIwIiAvPgoKICAKICA8cmVjdCBjbGFzcz0iY2ZnLWJveCIgeD0iMjQiIHk9IjIxMCIgd2lkdGg9IjE4NSIgaGVpZ2h0PSIxMjIiIC8+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iMjMzIj5SVCBJRDogMTIuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iMjUzIj5MT0NBTCBBUzogMTI8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iMjczIj5SRU1PVEUgQVM6IDEzPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMzQiIHk9IjI5MyI+TE9DQUwgSVA6IDEuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iMzEzIj5SRU1PVEUgSVA6IDEuMC4wLjI8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJjZmctYm94IiB4PSIyNCIgeT0iNTIwIiB3aWR0aD0iMTg1IiBoZWlnaHQ9IjEyMiIgLz4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjM0IiB5PSI1NDMiPlJUIElEOiAxMy4wLjAuMTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjM0IiB5PSI1NjMiPkxPQ0FMIEFTOiAxMzwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjM0IiB5PSI1ODMiPlJFTU9URSBBUzogMTI8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIzNCIgeT0iNjAzIj5MT0NBTCBJUDogMS4wLjAuMjwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjM0IiB5PSI2MjMiPlJFTU9URSBJUDogMS4wLjAuMTwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImNmZy1ib3giIHg9IjU0NSIgeT0iNDIiIHdpZHRoPSIxODUiIGhlaWdodD0iMTIyIiAvPgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNTU1IiB5PSI2NSI+UlQgSUQ6IDE1LjAuMC4wPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNTU1IiB5PSI4NSI+TE9DQUwgQVM6IDE1PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNTU1IiB5PSIxMDUiPlJFTU9URSBBUzogMTY8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI1NTUiIHk9IjEyNSI+TE9DQUwgSVA6IDIuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI1NTUiIHk9IjE0NSI+UkVNT1RFIElQOiAyLjAuMC4yPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iY2ZnLWJveCIgeD0iOTg1IiB5PSI0MiIgd2lkdGg9IjE4NSIgaGVpZ2h0PSIxMjIiIC8+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5OTUiIHk9IjY1Ij5SVCBJRDogMTYuMC4wLjA8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5OTUiIHk9Ijg1Ij5MT0NBTCBBUzogMTY8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5OTUiIHk9IjEwNSI+UkVNT1RFIEFTOiAxNTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9Ijk5NSIgeT0iMTI1Ij5MT0NBTCBJUDogMi4wLjAuMjwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9Ijk5NSIgeT0iMTQ1Ij5SRU1PVEUgSVA6IDIuMC4wLjE8L3RleHQ+CgogIAogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMzU1IiB5MT0iMjY1IiB4Mj0iNDM1IiB5Mj0iMjY1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iNTAzIiB5MT0iMjU0IiB4Mj0iNTQ4IiB5Mj0iMjIyIiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iNTAzIiB5MT0iMjY1IiB4Mj0iNTQ4IiB5Mj0iMjY1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iNTAzIiB5MT0iMjc2IiB4Mj0iNTQ4IiB5Mj0iMzA4IiAvPgoKICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjMzMCIgeTE9IjMxNSIgeDI9IjQ4NSIgeTI9IjQ0NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjM1NSIgeTE9IjU3NSIgeDI9IjQ4NSIgeTI9IjQ5NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjU4NSIgeTE9IjQzNSIgeDI9IjY5NSIgeTI9IjMwNSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjU4NSIgeTE9IjUwMCIgeDI9IjczMCIgeTI9IjYzNSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjgxNSIgeTE9IjI2NSIgeDI9IjkyNSIgeTI9IjI2NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9Ijg1MCIgeTE9IjY1NSIgeDI9Ijk3NSIgeTI9IjY1NSIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjEwNDUiIHkxPSIzMDUiIHgyPSIxMTU1IiB5Mj0iNDQ1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMTA5NSIgeTE9IjYzNSIgeDI9IjExNTUiIHkyPSI1MTUiIC8+CgogIAogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMTE5NSIgeTE9IjQyNSIgeDI9IjExNzUiIHkyPSIzNzUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIxMjA1IiB5MT0iMzM4IiB4Mj0iMTI2NSIgeTI9IjMxMiIgLz4KICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjEyMDUiIHkxPSIzNTgiIHgyPSIxMjY1IiB5Mj0iMzc4IiAvPgoKICA8bGluZSBjbGFzcz0ibGluayIgeDE9IjEyMTAiIHkxPSI1MjAiIHgyPSIxMTk1IiB5Mj0iNTk1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMTIyNSIgeTE9IjYxNSIgeDI9IjEyODUiIHkyPSI1OTgiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIxMjI1IiB5MT0iNjM1IiB4Mj0iMTI4NSIgeTI9IjY4MiIgLz4KCiAgCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iMjM1IiB5PSIyMTUiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjI5NSIgeT0iMjYyIj5BUzEyPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0ic3ctYm94IiB4PSI0MzUiIHk9IjIzOCIgd2lkdGg9IjY4IiBoZWlnaHQ9IjU0IiAvPgogIDx0ZXh0IGNsYXNzPSJzdy10ZXh0IiB4PSI0NjkiIHk9IjI2NSI+U1c8L3RleHQ+CiAgPHJlY3QgY2xhc3M9Imhvc3QtYm94IiB4PSI1NDgiIHk9IjIwOCIgd2lkdGg9IjI2IiBoZWlnaHQ9IjI0IiAvPgogIDxyZWN0IGNsYXNzPSJob3N0LWJveCIgeD0iNTQ4IiB5PSIyNTMiIHdpZHRoPSIyNiIgaGVpZ2h0PSIyNCIgLz4KICA8cmVjdCBjbGFzcz0iaG9zdC1ib3giIHg9IjU0OCIgeT0iMjk4IiB3aWR0aD0iMjYiIGhlaWdodD0iMjQiIC8+CgogIDxyZWN0IGNsYXNzPSJhcy1ib3giIHg9IjIzNSIgeT0iNTMwIiB3aWR0aD0iMTIwIiBoZWlnaHQ9Ijk1IiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSIyOTUiIHk9IjU3NyI+QVMxMzwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9InN3LWJveCIgeD0iNDg1IiB5PSI0MjAiIHdpZHRoPSIxMDAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9InN3LW1haW4tdGV4dCIgeD0iNTM1IiB5PSI0NjciPlNXPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI2OTUiIHk9IjIxNSIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iNzU1IiB5PSIyNjIiPkFTMTU8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJhcy1ib3giIHg9IjkyNSIgeT0iMjE1IiB3aWR0aD0iMTIwIiBoZWlnaHQ9Ijk1IiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSI5ODUiIHk9IjI2MiI+QVMxNjwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iNzMwIiB5PSI2MDgiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9Ijc5MCIgeT0iNjU1Ij5BUzE0PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI5NzUiIHk9IjYwOCIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI5NSIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iMTAzNSIgeT0iNjU1Ij5BUzE3PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSIxMTU1IiB5PSI0MjUiIHdpZHRoPSIxMjAiIGhlaWdodD0iOTUiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjEyMTUiIHk9IjQ3MiI+QVMxODwvdGV4dD4KCiAgCiAgPHJlY3QgY2xhc3M9InN3LWJveCIgeD0iMTE0MSIgeT0iMzIwIiB3aWR0aD0iNjQiIGhlaWdodD0iNTUiIC8+CiAgPHRleHQgY2xhc3M9InN3LXRleHQiIHg9IjExNzMiIHk9IjM0NyI+U1c8L3RleHQ+CiAgPHJlY3QgY2xhc3M9Imhvc3QtYm94IiB4PSIxMjY1IiB5PSIyOTgiIHdpZHRoPSIyOCIgaGVpZ2h0PSIyNiIgLz4KICA8cmVjdCBjbGFzcz0iaG9zdC1ib3giIHg9IjEyNjUiIHk9IjM2NCIgd2lkdGg9IjI4IiBoZWlnaHQ9IjI2IiAvPgoKICA8cmVjdCBjbGFzcz0ic3ctYm94IiB4PSIxMTYxIiB5PSI1OTUiIHdpZHRoPSI2NCIgaGVpZ2h0PSI1NSIgLz4KICA8dGV4dCBjbGFzcz0ic3ctdGV4dCIgeD0iMTE5MyIgeT0iNjIyIj5TVzwvdGV4dD4KICA8cmVjdCBjbGFzcz0ibm9kZS1wdXJwbGUiIHg9IjEyODUiIHk9IjU3OCIgd2lkdGg9IjU0IiBoZWlnaHQ9IjM4IiAvPgogIDx0ZXh0IGNsYXNzPSJub2RlLXB1cnBsZS10ZXh0IiB4PSIxMzEyIiB5PSI1OTciPjEzMDwvdGV4dD4KICA8cmVjdCBjbGFzcz0ibm9kZS1wdXJwbGUiIHg9IjEyODUiIHk9IjY2NCIgd2lkdGg9IjU0IiBoZWlnaHQ9IjM4IiAvPgogIDx0ZXh0IGNsYXNzPSJub2RlLXB1cnBsZS10ZXh0IiB4PSIxMzEyIiB5PSI2ODMiPjEzMTwvdGV4dD4KCiAgCiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIyOTUiIHk9IjE5NiIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTIuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9InZsYW4tbGFiZWwiIHg9IjM5NSIgeT0iMjU0IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj5WMTAwPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iMzQ1IiB5PSIzNjUiPjEuMC4wLjEvMzA8L3RleHQ+CiAgPHRleHQgY2xhc3M9InZsYW4tbGFiZWwiIHg9IjQ0NCIgeT0iNDYwIj5WMTAwPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iMjk1IiB5PSI1MTQiIHRleHQtYW5jaG9yPSJtaWRkbGUiPjEuMC4wLjIvMzA8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIyOTUiIHk9IjY1MCIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTMuMC4wLjAvMjQ8L3RleHQ+CgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iNzU1IiB5PSIxOTYiIHRleHQtYW5jaG9yPSJtaWRkbGUiPjE1LjAuMC4wLzI0PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iNzgwIiB5PSIzMzUiPjIuMC4wLjEvMzA8L3RleHQ+CgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iOTg1IiB5PSIxOTYiIHRleHQtYW5jaG9yPSJtaWRkbGUiPjE2LjAuMC4wLzI0PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iOTQ1IiB5PSIzMzUiPjIuMC4wLjIvMzA8L3RleHQ+CgogIDx0ZXh0IGNsYXNzPSJ2bGFuLWxhYmVsIiB4PSIxMjAyIiB5PSIzOTUiPlYxMjk8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIxMjAyIiB5PSI0MTMiPjE4LjAuMC4xMzQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIxMzAyIiB5PSIzMTYiPjE4LjAuMC4yLzI5PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iMTMwMiIgeT0iMzgyIj4xOC4wLjAuMy8yOTwvdGV4dD4KCiAgPHRleHQgY2xhc3M9InZsYW4tbGFiZWwiIHg9IjExMTgiIHk9IjU5NSI+VjEzMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjEyMjAiIHk9IjU0NiI+MTguMC4wLjEyOS8yOTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjEyMjAiIHk9IjU3MCI+MTguMC4wLjAvMjQ8L3RleHQ+Cjwvc3ZnPg==" /></p>

**Schemat źródłowy S5 — Końcowa topologia i polityki BGP.** <a id="fig-schemat-r-d-owy-s5-ko-cowa-topologia-i-polityki-bgp"></a> To końcowa wersja rysunku: obok topologii pokazuje listy IMPORT/EXPORT, `LOCAL_PREF` i wydłużanie `AS_PATH` przez prepend. IMPORT filtruje trasy otrzymane od sąsiadów, a EXPORT wybiera trasy wysyłane konkretnemu sąsiadowi. `LOCAL_PREF` wpływa na wybór wyjścia wewnątrz AS; prepend może wpłynąć na ocenę ścieżki przez inne AS, ale nie gwarantuje zmiany ich decyzji. Prefiksy na liście są ćwiczeniowymi etykietami — rysunek nie poświadcza, że należą do danego AS ani że wolno je rozgłaszać.


<p align="center"><img alt="Schemat źródłowy S5: topologia z filtrami IMPORT i EXPORT" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNjQwIDkyMCIgd2lkdGg9IjE2NDAiIGhlaWdodD0iOTIwIiByb2xlPSJpbWciIGFyaWEtbGFiZWxsZWRieT0idGl0bGU1IGRlc2M1Ij4KICA8dGl0bGUgaWQ9InRpdGxlNSI+U2NoZW1hdCBrb8WEY293eSB6IHRhYmxpY3kgeiBwb2xpdHlrYW1pIElNUE9SVCBpIEVYUE9SVDwvdGl0bGU+CiAgPGRlc2MgaWQ9ImRlc2M1Ij5Lb8WEY293eSBzY2hlbWF0IHNpZWNpIHogdGFibGljeTogQVMxMuKAk0FTMTgsIGfFgsOzd255IFNXLCBtYcWCeSBTVyBwcnp5IEFTMTIsIHNpZWNpIDEyLjEyLjAuMC8yNCBpIDEzLjEzLjAuMC8yNCBvcmF6IHBvbGl0eWtpIElNUE9SVCBpIEVYUE9SVCBwbyBwcmF3ZWogc3Ryb25pZS48L2Rlc2M+CiAgPGRlZnM+CiAgICA8c3R5bGU+CiAgICAgIC5iZyB7IGZpbGw6ICNmZmZmZmY7IH0KICAgICAgLmFzLWJveCB7IGZpbGw6ICNlOGYyZmM7IHN0cm9rZTogIzBiNjNjZTsgc3Ryb2tlLXdpZHRoOiAyLjQ7IHJ4OiA4OyB9CiAgICAgIC5hcy10ZXh0IHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDIxcHg7IGZvbnQtd2VpZ2h0OiA1MDA7IGZpbGw6ICMxZDRlZDg7IHRleHQtYW5jaG9yOiBtaWRkbGU7IGRvbWluYW50LWJhc2VsaW5lOiBjZW50cmFsOyB9CiAgICAgIC5zdy1ib3ggeyBmaWxsOiAjZmVmMWUxOyBzdHJva2U6ICNlYTU4MGM7IHN0cm9rZS13aWR0aDogMi4yOyByeDogNzsgfQogICAgICAuc3ctdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAxNnB4OyBmb250LXdlaWdodDogNTAwOyBmaWxsOiAjYzI0MTBjOyB0ZXh0LWFuY2hvcjogbWlkZGxlOyBkb21pbmFudC1iYXNlbGluZTogY2VudHJhbDsgfQogICAgICAuc3ctbWFpbi10ZXh0IHsgZm9udC1mYW1pbHk6ICJTZWdvZSBVSSIsIEFyaWFsLCBzYW5zLXNlcmlmOyBmb250LXNpemU6IDIwcHg7IGZvbnQtd2VpZ2h0OiA1MDA7IGZpbGw6ICNjMjQxMGM7IHRleHQtYW5jaG9yOiBtaWRkbGU7IGRvbWluYW50LWJhc2VsaW5lOiBjZW50cmFsOyB9CiAgICAgIC5ob3N0LWJveCB7IGZpbGw6ICNmMWY4ZTk7IHN0cm9rZTogIzNmNjIxMjsgc3Ryb2tlLXdpZHRoOiAyOyByeDogNDsgfQogICAgICAuY2ZnLWJveCB7IGZpbGw6ICNmNGY2Zjk7IHN0cm9rZTogIzk0YTNiODsgc3Ryb2tlLXdpZHRoOiAxLjI7IHJ4OiA1OyB9CiAgICAgIC5jZmctdGV4dCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBDb25zb2xhcywgbW9ub3NwYWNlOyBmb250LXNpemU6IDEzLjVweDsgZmlsbDogIzFlMjkzYjsgfQogICAgICAubGluayB7IHN0cm9rZTogIzMzNDE1NTsgc3Ryb2tlLXdpZHRoOiAyLjM7IGZpbGw6IG5vbmU7IHN0cm9rZS1saW5lY2FwOiByb3VuZDsgfQogICAgICAuaXAtbGFiZWwgeyBmb250LWZhbWlseTogIlNlZ29lIFVJIiwgQXJpYWwsIHNhbnMtc2VyaWY7IGZvbnQtc2l6ZTogMTVweDsgZmlsbDogIzFlMjkzYjsgfQogICAgICAudmxhbi1sYWJlbCB7IGZvbnQtZmFtaWx5OiAiU2Vnb2UgVUkiLCBBcmlhbCwgc2Fucy1zZXJpZjsgZm9udC1zaXplOiAxMy41cHg7IGZpbGw6ICMzMzQxNTU7IH0KICAgIDwvc3R5bGU+CiAgPC9kZWZzPgogIDxyZWN0IGNsYXNzPSJiZyIgeD0iMCIgeT0iMCIgd2lkdGg9IjE2NDAiIGhlaWdodD0iOTIwIiAvPgoKICAKICA8cmVjdCBjbGFzcz0iY2ZnLWJveCIgeD0iMjgiIHk9IjIxMCIgd2lkdGg9IjE5MiIgaGVpZ2h0PSIxNjYiIC8+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI0MCIgeT0iMjM0Ij5SVCBJRDogMTIuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI0MCIgeT0iMjU1Ij5MT0NBTCBBUzogMTI8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI0MCIgeT0iMjc2Ij5SRU1PVEUgQVM6IDEzPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNDAiIHk9IjI5NyI+TE9DQUwgSVA6IDEuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI0MCIgeT0iMzE4Ij5SRU1PVEUgSVA6IDEuMC4wLjI8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI0MCIgeT0iMzM5Ij5JTVBPUlQgRkk6IElNUE9SVDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjQwIiB5PSIzNjAiPkVYUE9SVCBGSTogQU5OT1VOQ0U8L3RleHQ+CgogIDxyZWN0IGNsYXNzPSJjZmctYm94IiB4PSIyOCIgeT0iNTQ1IiB3aWR0aD0iMTkyIiBoZWlnaHQ9IjEyOCIgLz4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjQwIiB5PSI1NjkiPlJUIElEOiAxMy4wLjAuMTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjQwIiB5PSI1OTAiPkxPQ0FMIEFTOiAxMzwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjQwIiB5PSI2MTEiPlJFTU9URSBBUzogMTI8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI0MCIgeT0iNjMyIj5MT0NBTCBJUDogMS4wLjAuMjwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjQwIiB5PSI2NTMiPlJFTU9URSBJUDogMS4wLjAuMTwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImNmZy1ib3giIHg9IjU0NSIgeT0iNDIiIHdpZHRoPSIxOTIiIGhlaWdodD0iMTI4IiAvPgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNTU3IiB5PSI2NiI+UlQgSUQ6IDE1LjAuMC4wPC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNTU3IiB5PSI4NyI+TE9DQUwgQVM6IDE1PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iNTU3IiB5PSIxMDgiPlJFTU9URSBBUzogMTY8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI1NTciIHk9IjEyOSI+TE9DQUwgSVA6IDIuMC4wLjE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI1NTciIHk9IjE1MCI+UkVNT1RFIElQOiAyLjAuMC4yPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iY2ZnLWJveCIgeD0iOTc1IiB5PSI0MiIgd2lkdGg9IjE5MiIgaGVpZ2h0PSIxMjgiIC8+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5ODciIHk9IjY2Ij5SVCBJRDogMTYuMC4wLjA8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5ODciIHk9Ijg3Ij5MT0NBTCBBUzogMTY8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSI5ODciIHk9IjEwOCI+UkVNT1RFIEFTOiAxNTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9Ijk4NyIgeT0iMTI5Ij5MT0NBTCBJUDogMi4wLjAuMjwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9Ijk4NyIgeT0iMTUwIj5SRU1PVEUgSVA6IDIuMC4wLjE8L3RleHQ+CgogIAogIDxyZWN0IGNsYXNzPSJjZmctYm94IiB4PSIxMjg1IiB5PSIxNjAiIHdpZHRoPSIzMjUiIGhlaWdodD0iMzM1IiAvPgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMTMwMCIgeT0iMTg2Ij5JTVBPUlQtSVB2NC1BUzEzLTE8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIxMzIwIiB5PSIyMTIiPjE2LjAuMC4wLzI0PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMTMyMCIgeT0iMjM0Ij4xOC4wLjAuMC8yNDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjEzMjAiIHk9IjI1NiI+MTcuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIxMzIwIiB5PSIyNzgiPjE0LjAuMC4wLzI0PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJjZmctdGV4dCIgeD0iMTMyMCIgeT0iMzAwIj4xNS4wLjAuMC8yNDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjEzMDAiIHk9IjMyOCI+TE9DIFBSRUYgMjAwMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjEzMDAiIHk9IjM1MCI+QUNDRVBUIFJFSkVDVC9EUk9QIC4uLjwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjEzMDAiIHk9IjM4OCI+RVhQT1JUIC0gLi4uIC0gQVMtMTMtMTwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjEzMjAiIHk9IjQxNCI+MTIuMC4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImNmZy10ZXh0IiB4PSIxMzIwIiB5PSI0MzYiPjEyLjEyLjAuMC8yNDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iY2ZnLXRleHQiIHg9IjEzMDAiIHk9IjQ2NiI+UFJFUEVORCBBUzEyLCBBUzEyIFtBUzEyXTwvdGV4dD4KCiAgCiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIzNTUiIHkxPSIyNzUiIHgyPSI0MzUiIHkyPSIyNzUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI1MDMiIHkxPSIyNjQiIHgyPSI1NDgiIHkyPSIyMzIiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI1MDMiIHkxPSIyNzUiIHgyPSI1NDgiIHkyPSIyNzUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSI1MDMiIHkxPSIyODYiIHgyPSI1NDgiIHkyPSIzMTgiIC8+CgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMzMwIiB5MT0iMzI1IiB4Mj0iNDg1IiB5Mj0iNDY1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMzU1IiB5MT0iNTk1IiB4Mj0iNDg1IiB5Mj0iNTE1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iNTg1IiB5MT0iNDU1IiB4Mj0iNjk1IiB5Mj0iMzE1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iNTg1IiB5MT0iNTIwIiB4Mj0iNzMwIiB5Mj0iNjY1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iODIwIiB5MT0iMjc1IiB4Mj0iOTI1IiB5Mj0iMjc1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iODUwIiB5MT0iNjg1IiB4Mj0iOTc1IiB5Mj0iNjg1IiAvPgogIDxsaW5lIGNsYXNzPSJsaW5rIiB4MT0iMTA1MCIgeTE9IjMxNSIgeDI9IjExNDUiIHkyPSI0NTUiIC8+CiAgPGxpbmUgY2xhc3M9ImxpbmsiIHgxPSIxMDk1IiB5MT0iNjY1IiB4Mj0iMTE0NSIgeTI9IjUzNSIgLz4KCiAgCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iMjM1IiB5PSIyMjUiIHdpZHRoPSIxMjAiIGhlaWdodD0iMTAwIiAvPgogIDx0ZXh0IGNsYXNzPSJhcy10ZXh0IiB4PSIyOTUiIHk9IjI3NSI+QVMxMjwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9InN3LWJveCIgeD0iNDM1IiB5PSIyNDgiIHdpZHRoPSI2OCIgaGVpZ2h0PSI1NCIgLz4KICA8dGV4dCBjbGFzcz0ic3ctdGV4dCIgeD0iNDY5IiB5PSIyNzUiPlNXPC90ZXh0PgogIDxyZWN0IGNsYXNzPSJob3N0LWJveCIgeD0iNTQ4IiB5PSIyMTgiIHdpZHRoPSIyNiIgaGVpZ2h0PSIyNCIgLz4KICA8cmVjdCBjbGFzcz0iaG9zdC1ib3giIHg9IjU0OCIgeT0iMjYzIiB3aWR0aD0iMjYiIGhlaWdodD0iMjQiIC8+CiAgPHJlY3QgY2xhc3M9Imhvc3QtYm94IiB4PSI1NDgiIHk9IjMwOCIgd2lkdGg9IjI2IiBoZWlnaHQ9IjI0IiAvPgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSIyMzUiIHk9IjU1NSIgd2lkdGg9IjEyMCIgaGVpZ2h0PSIxMDAiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjI5NSIgeT0iNjA1Ij5BUzEzPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0ic3ctYm94IiB4PSI0ODUiIHk9IjQzOCIgd2lkdGg9IjEwMCIgaGVpZ2h0PSIxMDAiIC8+CiAgPHRleHQgY2xhc3M9InN3LW1haW4tdGV4dCIgeD0iNTM1IiB5PSI0ODgiPlNXPC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI2OTUiIHk9IjIyNSIgd2lkdGg9IjEyNSIgaGVpZ2h0PSIxMDAiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9Ijc1NyIgeT0iMjc1Ij5BUzE1PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI5MjUiIHk9IjIyNSIgd2lkdGg9IjEyNSIgaGVpZ2h0PSIxMDAiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9Ijk4NyIgeT0iMjc1Ij5BUzE2PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI3MzAiIHk9IjYzNSIgd2lkdGg9IjEyMCIgaGVpZ2h0PSIxMDAiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9Ijc5MCIgeT0iNjg1Ij5BUzE0PC90ZXh0PgoKICA8cmVjdCBjbGFzcz0iYXMtYm94IiB4PSI5NzUiIHk9IjYzNSIgd2lkdGg9IjEyMCIgaGVpZ2h0PSIxMDAiIC8+CiAgPHRleHQgY2xhc3M9ImFzLXRleHQiIHg9IjEwMzUiIHk9IjY4NSI+QVMxNzwvdGV4dD4KCiAgPHJlY3QgY2xhc3M9ImFzLWJveCIgeD0iMTEzNSIgeT0iNDM4IiB3aWR0aD0iMTIwIiBoZWlnaHQ9IjEwMCIgLz4KICA8dGV4dCBjbGFzcz0iYXMtdGV4dCIgeD0iMTE5NSIgeT0iNDg4Ij5BUzE4PC90ZXh0PgoKICAKICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjI5NSIgeT0iMTg2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj4xMi4xMi4wLjAvMjQ8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIyOTUiIHk9IjIxMCIgdGV4dC1hbmNob3I9Im1pZGRsZSI+MTIuMC4wLjAvMjQ8L3RleHQ+CgogIDx0ZXh0IGNsYXNzPSJ2bGFuLWxhYmVsIiB4PSIzOTYiIHk9IjI2NCIgdGV4dC1hbmNob3I9Im1pZGRsZSI+VjEwMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0idmxhbi1sYWJlbCIgeD0iNDQ2IiB5PSI0ODIiPlYxMDA8L3RleHQ+CiAgPHRleHQgY2xhc3M9ImlwLWxhYmVsIiB4PSIzNDUiIHk9IjM4OCI+MS4wLjAuMS8zMDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjI5NSIgeT0iNTQwIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj4xLjAuMC4yLzMwPC90ZXh0PgoKICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjI5NSIgeT0iNjgyIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj4xMy4wLjAuMC8yNDwvdGV4dD4KICA8dGV4dCBjbGFzcz0iaXAtbGFiZWwiIHg9IjI5NSIgeT0iNzA2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIj4xMy4xMy4wLjAvMjQ8L3RleHQ+CgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iNzU3IiB5PSIyMTAiIHRleHQtYW5jaG9yPSJtaWRkbGUiPjE1LjAuMC4wLzI0PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iNzg1IiB5PSIzNTUiPjIuMC4wLjEvMzA8L3RleHQ+CgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iOTg3IiB5PSIyMTAiIHRleHQtYW5jaG9yPSJtaWRkbGUiPjE2LjAuMC4wLzI0PC90ZXh0PgogIDx0ZXh0IGNsYXNzPSJpcC1sYWJlbCIgeD0iOTQ1IiB5PSIzNTUiPjIuMC4wLjIvMzA8L3RleHQ+Cjwvc3ZnPg==" /></p>

**Schemat A — szkielet domen routingu.** Przełącznik SW jest węzłem warstwy 2. Nie jest systemem autonomicznym i sam nie zestawia sesji BGP. Na rysunku występują routery AS12, AS13, AS14, AS15, AS16, AS17 oraz **AS18**. Zdjęcie tablicy nie pozwalało wiarygodnie odczytać odręcznego numeru; wcześniejszy odczyt AS10 był błędny. Użytkownik potwierdził, że prowadzący zapisał AS18. Numer ASN i prefiks IPv4 `18.0.0.0` są odrębnymi informacjami, nawet jeśli ich zapis liczbowy się pokrywa. Linie przez SW oznaczają fizyczną infrastrukturę przełączaną; logiczna łączność IP i sąsiedztwo BGP wymagają osobnej podsieci/segmentu VLAN i konfiguracji po obu końcach.

**Diagram 8.3.7-B — Szkielet systemów autonomicznych i przełączania L2.** <a id="fig-diagram-8-3-7-b-szkielet-system-w-autonomicznych-i-prze-czania-l2"></a>

```mermaid
flowchart LR
  AS12["AS12<br/>router brzegowy"] ---|"tranzyt L2; dedykowany VLAN/podsieć"| SW["SW<br/>przełączanie L2"]
  AS13["AS13<br/>router brzegowy"] ---|"tranzyt L2; dedykowany VLAN/podsieć"| SW
  AS14["AS14"] ---|"osobny segment logiczny"| SW
  AS15["AS15"] ---|"osobny segment logiczny"| SW
  AS15 ---|"łącze L3 / prefiks tranzytowy"| AS16["AS16"]
  AS14 ---|"łącze L3 / prefiks tranzytowy"| AS17["AS17"]
  AS16 ---|"łącze L3 / prefiks tranzytowy"| AS18["AS18<br/>router brzegowy"]
  AS17 ---|"łącze L3 / prefiks tranzytowy"| AS18
```

To rysunek pojęciowy, a nie kompletna konfiguracja. Fizyczne połączenie dwóch routerów przez przełącznik nie wystarcza do BGP: oba muszą mieć adresy w tej samej podsieci tranzytowej (albo osiągać się przez poprawnie skonfigurowane eBGP multihop), połączenie musi przepuszczać ruch, a ASN sąsiada i polityka muszą być zgodne. Jeżeli kilka łączy współdzieli jeden fizyczny switch, separację zapewniają odrębne VLAN-y albo odrębne podsieci routowane; nie należy przypisywać tej samej podsieci do niepowiązanych portów/VLAN-ów.

W prostym przykładzie dwóch routerów wartości z tablicy można czytać jako parę końców jednego łącza: lokalny adres `1.0.0.1/30` i zdalny `1.0.0.2/30`, lokalny AS12 i zdalny AS13 (na drugim routerze role LOCAL/REMOTE są odwrotne). Schematy podają również `2.0.0.1/30` i `2.0.0.2/30` dla pary AS15–AS16. Nie kopiujemy tych adresów do konfiguracji rzeczywistej: bloki `1.0.0.0/8` i `2.0.0.0/8` nie są prywatnymi zakresami RFC 1918 ani blokami dokumentacyjnymi. W przykładach i laboratoriach należy używać adresów zarezerwowanych do dokumentacji, np. `192.0.2.0/24`, `198.51.100.0/24` i `203.0.113.0/24`, albo własnych adresów laboratoryjnych.

**Schemat B — sieci końcowe i punkty dostępu.** W rozwiniętych szkicach AS12 ma przyłączony przełącznik dostępowy i trzy hosty; AS18 ma dwie gałęzie przez dodatkowe przełączniki. To ilustracja, że system autonomiczny może ogłaszać wiele prefiksów pochodzących z własnych sieci, a nie tylko podsieć łącza tranzytowego. Hosty nie zestawiają sesji BGP: ich brama routuje ruch, a BGP działa pomiędzy routerami.

**Diagram 8.3.7-C — Sieci dostępowe ogłaszane przez router brzegowy.** <a id="fig-diagram-8-3-7-c-sieci-dost-powe-og-aszane-przez-router-brzegowy"></a>

```mermaid
flowchart LR
  H1["Host A"] --- SW12["SW dostępowy AS12"]
  H2["Host B"] --- SW12
  H3["Host C"] --- SW12
  SW12 --- R12["Router brzegowy\nAS12"]
  R12 --- TRANSIT["Sieć tranzytowa / peerzy BGP"]
  TRANSIT --- R18["Router brzegowy\nAS18"]
  R18 --- SW18a["SW / VLAN 129"]
  SW18a --- N18a["Sieć końcowa A"]
  SW18a --- N18b["Sieć końcowa B"]
  R18 --- SW18b["SW / VLAN 130"]
  SW18b --- N18c["Sieć końcowa C"]
  SW18b --- N18d["Sieć końcowa D"]
```

W oryginalnym rysunku przy tych gałęziach zapisano m.in. `18.0.0.2/29`, `18.0.0.3/29`, `18.0.0.129/29`, `18.0.0.134` oraz `18.0.0.0/24`. Prefiks `/29` obejmuje osiem adresów. `18.0.0.2/29` i `.3/29` należą do podsieci `18.0.0.0/29` (hosty `.1–.6`), natomiast `.129/29` i `.134/29` do `18.0.0.128/29` (hosty `.129–.134`). Dlatego host `.2` nie może używać `.129` jako bramy w zwykłej konfiguracji: to inna podsieć. `18.0.0.0/24` nie jest przestrzenią prywatną RFC 1918. ASN AS18 oraz adres IPv4 `18.0.0.0/24` to odrębne pola; ich podobny zapis nie oznacza zależności. Diagram B zachowuje relacje (router → switch → segment/host), ale nie utrwala niespójnego planu adresacji.

**Schemat C — polityka IMPORT i EXPORT.** Końcowy rysunek umieszcza polityki obok routera AS13. Kierunki należy zawsze rozumieć z perspektywy konkretnego routera:

**Diagram 8.3.7-D — Przepływ tras przez filtry IMPORT i EXPORT.** <a id="fig-diagram-8-3-7-d-przep-yw-tras-przez-filtry-import-i-export"></a>

```mermaid
flowchart LR
  PEER["Sąsiedzi BGP"] -->|"UPDATE odebrane"| IMP["IMPORT\nwalidacja i filtr wejściowy"]
  IMP --> LOC["RIB BGP / wybór trasy<br/>LOCAL_PREF, AS_PATH, MED"]
  OWN["Własne, zatwierdzone prefiksy"] --> EXP["EXPORT\nfiltr wyjściowy"]
  LOC --> EXP
  EXP -->|"dozwolone UPDATE"| PEER
  ROA["ROA / walidacja RPKI"] -. "stan originu" .-> IMP
```

- **IMPORT** działa na trasach odbieranych od danego sąsiada. Sprawdza się dozwolone prefiksy i długości, ASN pochodzenia, liczbę tras, relację handlową oraz stan walidacji. Dopiero zaakceptowane trasy mogą uczestniczyć w wyborze ścieżki.
- **LOCAL_PREF** wybiera preferowany kierunek wyjścia w obrębie jednego AS; wyższa wartość jest zwykle preferowana. To lokalna polityka i zwykle nie jest przekazywana przez eBGP do innego AS.
- **EXPORT** określa, które trasy wolno ogłosić danemu sąsiadowi. Reguła `AS_PATH prepend` dopisuje własny ASN do ścieżki przy ogłaszaniu, aby wpływać na postrzeganą długość trasy przez innych; nie stanowi gwarancji wyboru przez zewnętrzne AS.
- Na tablicy przy IMPORT zapisano prefiksy `16.0.0.0/24`, `18.0.0.0/24`, `17.0.0.0/24`, `14.0.0.0/24`, `15.0.0.0/24` i `LOCAL PREF 2000`; przy EXPORT zapisano m.in. `12.0.0.0/24`, `12.12.0.0/24` oraz prepend ASN12. To przykładowa treść filtra, ale nie można potwierdzić, że te konkretne publiczne prefiksy należą do wymienionych systemów autonomicznych. Należy traktować je jako etykiety ćwiczeniowe, nie wzorzec produkcyjny.

| Wersja źródłowa z `ADD3/img4`   | Co wnosi do scalonego omówienia                                                     | Co wymaga ostrożności                                                                                                                              |
| ------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Odręczny schemat topologii BGP  | Bazowy układ domen AS i łączy.                                                      | Odręczny numer po prawej jest nieczytelny na fotografii; użytkownik potwierdził, że prowadzący zapisał AS18. Prefiks IPv4 nie pozwala ustalić ASN. |
| Schemat źródłowy S2             | Szkielet AS12–AS18, przełącznik L2 oraz podstawowe prefiksy.                        | Linie przez SW nie dowodzą wspólnej podsieci ani sąsiedztwa BGP.                                                                                   |
| Schemat źródłowy S3             | Ramki z Router ID, LOCAL AS, REMOTE AS oraz LOCAL/REMOTE IP; przykłady łączy `/30`. | Router ID nie jest adresem peer-a; etykiety z zakresów publicznych są ćwiczeniowe.                                                                 |
| Schemat źródłowy S4             | Dodatkowe przełączniki i sieci końcowe w AS12 i AS18.                               | Część masek, VLAN-ów i adresów w rysunkach jest niespójna albo nakładająca się.                                                                    |
| Schemat źródłowy S5             | Listy IMPORT/EXPORT, LOCAL_PREF i AS_PATH prepend.                                  | Nieczytelne/nieuzasadnione prefiksy nie są dowodem własności ani uprawnienia do ogłaszania.                                                        |
| Dodatkowe warianty przerysowane | Powielają te same etapy topologii.                                                  | Nie są niezależnym źródłem; ewentualne różnice porównano z zapisem tablicy.                                                                        |

W ten sposób zachowujemy wszystkie odrębne elementy widoczne na kolejnych wersjach schematu: hierarchię AS, przełączanie L2, sąsiedztwa i parametry BGP, hostowe sieci brzegowe oraz polityki importu/eksportu. Powtarzające się przerysowania nie są kopiowane jako osobne, sprzeczne „prawdziwe” topologie.

#### Przykład routingu symetrycznego i asymetrycznego <a id="sec-8-3-8"></a>

Routing jest kierunkowy: router podejmuje decyzję osobno dla każdego pakietu na podstawie własnej tablicy i polityki. Trasa z A do B może więc przebiegać przez inne routery niż trasa powrotna z B do A. Nazywa się to routingiem asymetrycznym. To samo w sobie nie jest błędem, ale zapory stanowe, NAT, filtrowanie źródeł lub niesymetryczne ścieżki operatora mogą wymagać, aby ruch powrotny był osiągalny i zgodny z regułami. „Połączenie zapasowe” istnieje dopiero wtedy, gdy jest alternatywna trasa i mechanizm, który może ją wybrać po awarii; sam drugi kabel nie gwarantuje przełączenia.

### Technologie operatorskie: MPLS oraz VPLS <a id="sec-8-4"></a>

#### MPLS (Multiprotocol Label Switching) <a id="sec-8-4-1"></a>

**MPLS** dodaje do pakietu etykietę, na podstawie której routery w domenie operatora przekazują ruch wzdłuż skonfigurowanej lub sygnalizowanej ścieżki. Typowy wpis stosu etykiet ma 32 bity: 20 bitów etykiety, 3 bity klasy ruchu, 1 bit dna stosu i 8 bitów TTL. Na brzegu sieci operatora etykieta może zostać nałożona (**push**), w rdzeniu zamieniona (**swap**), a na wyjściu zdjęta (**pop**). MPLS nie jest samo w sobie protokołem routingu klienta ani synonimem VPN.

#### VPLS (Virtual Private LAN Service) <a id="sec-8-4-2"></a>

**VPLS** jest usługą L2 VPN, która może połączyć oddziały klienta w emulowaną sieć Ethernet przez sieć operatora. W podstawowym modelu VPLS routery PE operatora tworzą pseudowire i uczą się adresów MAC klienta. Klient może zachować wspólny segment L2 pomiędzy lokalizacjami, dlatego mechanizmy takie jak rozgłoszenia Ethernet mogą przechodzić przez usługę. To nie oznacza, że każdy tunel MPLS automatycznie jest VPLS ani że operator zawsze przenosi pojedynczy VLAN bez dodatkowej konfiguracji.

#### EVPN (Ethernet VPN) <a id="sec-8-4-3"></a>

**EVPN** jest płaszczyzną sterowania do ogłaszania osiągalności Ethernet. Może działać nad MPLS lub VXLAN; nie jest nazwą jednego konkretnego transportu ani synonimem VPLS.

#### VXLAN (Virtual Extensible LAN) <a id="sec-8-4-4"></a>

**VXLAN** przenosi ramki warstwy 2 jako enkapsulowany ruch UDP przez sieć IP. 24-bitowy identyfikator VNI pozwala utworzyć około 16,7 miliona segmentów logicznych. Więcej o warstwach fizycznej i nakładkowej w topologii centrum danych opisano w [sekcji o praktyce operatorskiej](#sec-11-4).

| Pojęcie | Co zapewnia                                                                                               | Czego samo nie zapewnia                                                                         |
| ------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| MPLS    | Przekazywanie ruchu według etykiet wewnątrz domeny operatora; może być podstawą różnych usług.            | Nie tworzy automatycznie wspólnej domeny Ethernet ani bezpośredniej sesji OSPF CE–CE.           |
| VPLS    | Emuluje usługę Ethernet L2 pomiędzy lokalizacjami; umożliwia przenoszenie ramek klienta przez pseudowire. | Nie gwarantuje właściwej adresacji, MTU ani poprawnej konfiguracji STP/OSPF po stronie klienta. |
| EVPN    | Płaszczyzna sterowania do ogłaszania osiągalności Ethernet; może działać nad MPLS lub VXLAN.              | Nie należy traktować go jako jednego konkretnego transportu ani jako nazwy innej dla VPLS.      |

**MTU ma znaczenie w usługach MPLS/VPLS.** Każda etykieta i dodatkowy nagłówek zużywają miejsce w ramce transportowej. Operator musi zapewnić wystarczające MTU dla maksymalnej ramki klienta wraz z narzutem usługi. Jeśli nie, część dużych ramek lub pakietów może być odrzucana. Przy OSPF uruchomionym między routerami klienta przez VPLS trzeba dodatkowo uzgodnić MTU IP prezentowane interfejsom oraz ustawienia OSPF; dostęp do wspólnego L2 nie usuwa pozostałych wymagań sąsiedztwa.

### Najważniejsze informacje do zapamiętania

- Router wybiera trasę z użyciem źródła i polityki routingu, a następnie przekazuje pakiet według najdłuższego dopasowania prefiksu; AD jest lokalne dla platformy.
- OSPF synchronizuje stan łączy w obszarze i oblicza trasy SPF; BGP wymienia ścieżki i stosuje polityki pomiędzy AS.
- Sąsiedztwo OSPF nie jest tym samym co osiągalność trasą. MTU, obszar i zgodność parametrów wpływają na zestawienie przyległości.

### Pytania kontrolne

**1. Czy RT1 może otrzymać trasę do sieci za RT5 przez RT3 bez bezpośredniej sesji OSPF z RT5?**

Odpowiedź: Tak, jeśli RT1 i RT3 oraz RT3 i RT5 tworzą wymagane przyległości OSPF, a ogłoszenia i obszary są poprawne. RT1 nie tworzy wtedy bezpośredniej przyległości z RT5; poznaje trasę wieloskokową przez RT3.

**2. Co oznaczają LOCAL_PREF i MED w BGP?**

Odpowiedź: LOCAL_PREF wyraża preferencję wyjścia z jednego AS; wyższa wartość jest preferowana i atrybut służy polityce wewnętrznej. MED jest wskazówką dla sąsiedniego AS dotyczącą punktu wejścia; niższa wartość jest zwykle preferowana, ale porównanie i wynik zależą od polityki oraz implementacji.

## Warstwa transportowa: protokoły TCP i UDP oraz fragmentacja IP <a id="sec-9"></a>

### Porównanie protokołów TCP i UDP <a id="sec-9-1"></a>

Zadaniem warstwy transportowej (L4) jest zapewnienie logicznej komunikacji pomiędzy konkretnymi procesami (aplikacjami) uruchomionymi na hostach końcowych. Adresacja w tej warstwie odbywa się za pomocą 16-bitowych numerów portów (zakres 0–65535).

| **Cecha / Parametr**                | **TCP (Transmission Control Protocol – RFC 9293)**                                                                                                                                  | **UDP (User Datagram Protocol – RFC 768)**                                                                |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Numer protokołu IP**              | 6                                                                                                                                                                                   | 17                                                                                                        |
| **Charakter połączenia**            | Połączeniowy (wymaga nawiązania sesji przed wysłaniem danych i jej formalnego zamknięcia).                                                                                          | Bezpołączeniowy (wysyła datagramy natychmiast bez wcześniejszego uzgadniania sesji).                      |
| **Obsługa utraty danych**           | Potwierdzenia (ACK) i retransmisje pomagają wykrywać i odzyskiwać utracone segmenty podczas działającego połączenia; awaria lub zerwanie sesji może zakończyć się błędem aplikacji. | UDP nie retransmituje datagramów w samym protokole; może to robić warstwa aplikacji.                      |
| **Kolejność danych**                | Dane przekazywane aplikacji są uporządkowane według numerów sekwencyjnych.                                                                                                          | UDP nie zapewnia kolejności ani ochrony przed duplikatami.                                                |
| **Kontrola przepływu i przeciążeń** | TCP ma kontrolę przepływu i przeciążenia.                                                                                                                                           | UDP nie ma tych mechanizmów w samym protokole; aplikacja lub protokół nad nim może je wdrażać (np. QUIC). |
| **Rozmiar nagłówka**                | Minimum 20 bajtów (do 60 B z opcjami).                                                                                                                                              | Stały: dokładnie 8 bajtów (port źródłowy, docelowy, długość, suma kontrolna).                             |
| **Typowe zastosowania**             | WWW (HTTP/1.1, HTTP/2), poczta (SMTP, IMAP, POP3), SSH, FTP, transfer plików, bazy danych.                                                                                          | DNS (zapytania), DHCP, strumieniowanie wideo/audio (VoIP, RTP), gry sieciowe online, SNMP, QUIC (HTTP/3). |

#### Segment TCP wewnątrz pakietu IP <a id="sec-9-1-1"></a>

W warstwie transportowej jednostką TCP jest **segment**: nagłówek TCP wraz z fragmentem strumienia danych. Całość jest przenoszona w **pakiecie IP**. Diagram przedstawia pola nagłówka w grupach, nie ich dokładne położenie bit po bicie.

**Rysunek 9.1-A — Segment TCP przenoszony w pakiecie IP.** <a id="fig-rysunek-9-1-a-segment-tcp-przenoszony-w-pakiecie-ip"></a>

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="405" style="width:100%;height:auto;max-width:100%" viewBox="0 0 1000 405" role="img" aria-labelledby="tcp-packet-title">
<title id="tcp-packet-title">Pakiet IP zawierający segment TCP</title>
<rect x="0" y="0" width="1000" height="405" fill="#ffffff"/>
<rect x="25" y="18" width="950" height="350" rx="12" fill="#f5f9ff" stroke="#455a64" stroke-width="3"/>
<text x="500" y="48" text-anchor="middle" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#263238">PAKIET IP (IPv4 albo IPv6)</text>
<rect x="60" y="65" width="880" height="44" rx="6" fill="#1565c0"/>
<text x="500" y="93" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#ffffff">Nagłówek IP · adres źródłowy i docelowy · TTL / Hop Limit · inne pola</text>
<rect x="60" y="121" width="880" height="225" rx="8" fill="#e3f2fd" stroke="#1976d2" stroke-width="2"/>
<text x="500" y="147" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="bold" fill="#0d47a1">SEGMENT TCP = nagłówek TCP + dane</text>
<rect x="78" y="160" width="205" height="54" rx="5" fill="#42a5f5"/>
<text x="180" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="180">Port źródłowy</tspan><tspan x="180" dy="18">16 bitów</tspan></text>
<rect x="283" y="160" width="205" height="54" fill="#1e88e5"/>
<text x="385" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="385">Port docelowy</tspan><tspan x="385" dy="18">16 bitów</tspan></text>
<rect x="488" y="160" width="226" height="54" fill="#00897b"/>
<text x="601" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="601">Numer sekwencyjny (SEQ)</tspan><tspan x="601" dy="18">32 bity</tspan></text>
<rect x="714" y="160" width="208" height="54" rx="5" fill="#00695c"/>
<text x="818" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="818">Numer potwierdzenia (ACK)</tspan><tspan x="818" dy="18">32 bity</tspan></text>
<rect x="78" y="222" width="230" height="54" rx="5" fill="#7e57c2"/>
<text x="193" y="245" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="193">Długość nagłówka</tspan><tspan x="193" dy="18">i flagi TCP</tspan></text>
<rect x="308" y="222" width="145" height="54" fill="#5e35b1"/>
<text x="380" y="245" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="380">Okno</tspan><tspan x="380" dy="18">16 bitów</tspan></text>
<rect x="453" y="222" width="170" height="54" fill="#8e24aa"/>
<text x="538" y="245" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="538">Suma kontrolna</tspan><tspan x="538" dy="18">16 bitów</tspan></text>
<rect x="623" y="222" width="145" height="54" fill="#ad1457"/>
<text x="695" y="245" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="695">Urgent pointer</tspan><tspan x="695" dy="18">16 bitów</tspan></text>
<rect x="768" y="222" width="154" height="54" rx="5" fill="#c2185b"/>
<text x="845" y="245" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="845">Opcje i padding</tspan><tspan x="845" dy="18">opcjonalne</tspan></text>
<rect x="78" y="284" width="844" height="44" rx="5" fill="#ffb74d"/>
<text x="500" y="312" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" font-weight="bold" fill="#4e342e">Dane TCP · fragment strumienia bajtów aplikacji</text>
<text x="500" y="390" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#37474f">Nagłówek TCP: co najmniej 20 B, maksymalnie 60 B z opcjami · rysunek poglądowy, nie w skali</text>
</svg>
</div>

Numer sekwencyjny i potwierdzenia TCP pomagają odtworzyć uporządkowany strumień bajtów; **TCP nie zachowuje granic komunikatów aplikacji**. Flagi `SYN`, `ACK`, `FIN` i `RST` opisano przy [zestawianiu i zamykaniu połączenia TCP](#sec-9-2), a numery portów — w [tabeli usług](#sec-9-3).

#### Datagram UDP wewnątrz pakietu IP <a id="sec-9-1-2"></a>

UDP przenosi **datagram**: stały ośmiobajtowy nagłówek i dane aplikacji. Datagram UDP jest ładunkiem pakietu IP; porty wskazują procesy po obu stronach, a pole Length obejmuje nagłówek UDP i dane.

**Rysunek 9.1-B — Datagram UDP przenoszony w pakiecie IP.** <a id="fig-rysunek-9-1-b-datagram-udp-przenoszony-w-pakiecie-ip"></a>

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="335" style="width:100%;height:auto;max-width:100%" viewBox="0 0 1000 335" role="img" aria-labelledby="udp-datagram-title">
<title id="udp-datagram-title">Pakiet IP zawierający datagram UDP</title>
<rect x="0" y="0" width="1000" height="335" fill="#ffffff"/>
<rect x="25" y="18" width="950" height="282" rx="12" fill="#f5f9ff" stroke="#455a64" stroke-width="3"/>
<text x="500" y="48" text-anchor="middle" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#263238">PAKIET IP (IPv4 albo IPv6)</text>
<rect x="60" y="65" width="880" height="42" rx="6" fill="#1565c0"/>
<text x="500" y="92" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" fill="#ffffff">Nagłówek IP · adres źródłowy i docelowy · TTL / Hop Limit · inne pola</text>
<rect x="60" y="119" width="880" height="166" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
<text x="500" y="145" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="bold" fill="#1b5e20">DATAGRAM UDP = nagłówek UDP + dane</text>
<rect x="78" y="158" width="211" height="58" rx="5" fill="#43a047"/>
<text x="183" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="183">Port źródłowy</tspan><tspan x="183" dy="18">16 bitów</tspan></text>
<rect x="289" y="158" width="211" height="58" fill="#2e7d32"/>
<text x="394" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="394">Port docelowy</tspan><tspan x="394" dy="18">16 bitów</tspan></text>
<rect x="500" y="158" width="211" height="58" fill="#00897b"/>
<text x="605" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="605">Długość datagramu</tspan><tspan x="605" dy="18">16 bitów</tspan></text>
<rect x="711" y="158" width="211" height="58" rx="5" fill="#00695c"/>
<text x="816" y="183" text-anchor="middle" font-family="Arial, sans-serif" font-size="13" fill="#ffffff"><tspan x="816">Suma kontrolna</tspan><tspan x="816" dy="18">16 bitów</tspan></text>
<rect x="78" y="226" width="844" height="42" rx="5" fill="#ffcc80"/>
<text x="500" y="253" text-anchor="middle" font-family="Arial, sans-serif" font-size="15" font-weight="bold" fill="#4e342e">Dane aplikacji</text>
<text x="500" y="326" text-anchor="middle" font-family="Arial, sans-serif" font-size="14" fill="#37474f">Nagłówek UDP ma zawsze 8 B · pola pokazano w kolejności, nie w skali</text>
</svg>
</div>

UDP nie zapewnia w samym protokole retransmisji ani uporządkowania datagramów; aplikacja może zbudować te funkcje osobno. Suma kontrolna UDP jest wymagana w IPv6 (z wyjątkami dla szczególnych tuneli), a w IPv4 może być pominięta. Działanie UDP dobrze porównać z [TCP](#sec-9-1-1) i z [portami DNS oraz DHCP](#sec-9-3).

### Mechanizm działania TCP: 3-Way Handshake, flagi i potwierdzenia ACK <a id="sec-9-2"></a>

Każdy bajt danych przesyłany w połączeniu TCP jest numerowany. W nagłówku TCP znajdują się dwa kluczowe pola 32-bitowe: Sequence Number (SEQ – numer sekwencyjny pierwszego bajtu danych w bieżącym segmencie) oraz Acknowledgment Number (ACK – numer kolejnego bajtu, którego odbiorca oczekuje; jest to potwierdzenie kumulatywne oznaczające, że wszystkie bajty aż do ACK−1 zostały poprawnie odebrane) \[Wykład\].

- **Najważniejsze flagi sterujące w nagłówku TCP:** SYN (Synchronize – synchronizacja numerów sekwencyjnych przy otwieraniu połączenia), ACK (Acknowledgment – pole potwierdzenia jest ważne), FIN (Finish – poprawne zakończenie wysyłania danych), RST (Reset – natychmiastowe, awaryjne zerwanie połączenia), PSH (Push – wskazówka dotycząca przekazywania danych do aplikacji; nie definiuje granic komunikatów i nie gwarantuje natychmiastowego odczytu), URG (Urgent – dane priorytetowe).

**Odczyt flag TCP w Wiresharku:** po rozwinięciu nagłówka TCP można sprawdzić, które flagi ustawiono w danym segmencie. Filtry wyświetlania pozwalają zawęzić listę, np. `tcp.flags.syn == 1` pokazuje segmenty z SYN, `tcp.flags.ack == 1` z ACK, a `tcp.flags.reset == 1` z RST. Przykład `tcp.flags.syn == 1 && tcp.flags.ack == 0` wybiera żądania SYN bez potwierdzenia SYN/ACK. Filtr wyświetlania działa na już zarejestrowanym przechwyceniu; nie należy mylić go z filtrem przechwytywania, który ogranicza pakiety zapisywane podczas rejestracji.

**Diagram 9.2-A — Trójfazowe zestawienie połączenia TCP.** <a id="fig-diagram-9-2-a-tr-jfazowe-zestawienie-po-czenia-tcp"></a>

```mermaid
sequenceDiagram
  participant C as Klient
  participant S as Serwer
  C->>S: SYN (SEQ = x)
  S-->>C: SYN-ACK (SEQ = y, ACK = x + 1)
  C->>S: ACK (SEQ = x + 1, ACK = y + 1)
  Note over C,S: Połączenie ustanowione · strumień bajtów
  C->>S: FIN, ACK
  S-->>C: ACK
  S->>C: FIN, ACK
  C-->>S: ACK · zamknięcie połączenia
```

### Zakresy portów i zestawienie portów znanych usług \[Wykład\] <a id="sec-9-3"></a>

> [!IMPORTANT]
> **MATERIAŁ DO SAMODZIELNEGO PRZYGOTOWANIA** — w transkrypcji pierwszego wykładu prowadzący pytał o porty usług i prosił, by przygotować je na kolejne zajęcia. Szczególnie zwrócił uwagę na FTP; poniższa tabela podaje standardowe porty, ale port usługi może być zmieniony w konfiguracji.

Zgodnie z wytycznymi IANA (RFC 6335) przestrzeń 16-bitowych numerów portów dzieli się na trzy zakresy: Porty dobrze znane (Well-Known Ports: 0–1023 – przydzielane usługom systemowym przez IANA), Porty zarejestrowane (Registered Ports: 1024–49151) oraz Porty dynamiczne/efemeryczne (Dynamic/Private Ports: 49152–65535 – używane tymczasowo po stronie klienta).

| **Numer portu** | **Protokół L4** | **Usługa / Protokół aplikacji** | **Opis i uwagi egzaminacyjne \[Wykład\]**                                                                                                          |
| --------------- | --------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **20 / 21**     | TCP             | FTP (File Transfer Protocol)    | Port 21: kanał sterujący (komendy); Port 20: kanał transmisji danych (w trybie aktywnym). Nieszyfrowany.                                           |
| **22**          | TCP             | SSH; SFTP/SCP                   | Zdalna powłoka i transfer plików przez SSH. SFTP i SCP nie są odmianami FTP.                                                                       |
| **23**          | TCP             | Telnet                          | Zdalny dostęp terminalowy bez szyfrowania (cały ruch, w tym hasła, idzie otwartym tekstem).                                                        |
| **25**          | TCP             | SMTP                            | Wysyłanie i przekazywanie poczty elektronicznej pomiędzy serwerami pocztowymi (MTA).                                                               |
| **53**          | UDP oraz TCP    | DNS (Domain Name System)        | UDP/53: standardowe zapytania o nazwy domenowe; TCP/53: transfery stref (AXFR/IXFR) oraz duże odpowiedzi (powyżej limitu UDP / DNSSEC) \[Wykład\]. |
| **67 / 68**     | UDP             | DHCP                            | Port 67: serwer DHCP; Port 68: klient DHCP.                                                                                                        |
| **69**          | UDP             | TFTP (Trivial FTP)              | Uproszczony transfer plików bez uwierzytelniania (używany m.in. przy rozruchu sieciowym PXE).                                                      |
| **80**          | TCP             | HTTP                            | Nieszyfrowany protokół stron WWW.                                                                                                                  |
| **110 / 143**   | TCP             | POP3 (110) / IMAP (143)         | Protokoły odbierania poczty elektronicznej (wersje szyfrowane TLS: POP3S – 995, IMAPS – 993).                                                      |
| **123**         | UDP             | NTP (Network Time Protocol)     | Synchronizacja czasu zegarów systemowych w sieci.                                                                                                  |
| **161 / 162**   | UDP             | SNMP                            | Monitorowanie i zarządzanie urządzeniami sieciowymi (161 – odpytywanie agenta, 162 – powiadomienia Trap).                                          |
| **179**         | TCP             | BGP                             | Wymiana tablic routingu między systemami autonomicznymi.                                                                                           |
| **443**         | TCP oraz UDP    | HTTPS (HTTP over TLS / QUIC)    | TCP/443: HTTP/1.1 i HTTP/2 szyfrowane TLS; UDP/443: protokół QUIC / HTTP/3.                                                                        |
| **445**         | TCP             | SMB / CIFS                      | Współdzielenie plików i drukarek w sieciach Windows / Samba w Linux.                                                                               |
| **853**         | TCP             | DoT (DNS over TLS)              | DNS przez TLS; standardowy port DoT to TCP/853.                                                                                                    |
| **853**         | UDP             | DoQ (DNS over QUIC)             | DNS przez QUIC; standardowy port DoQ to UDP/853.                                                                                                   |

### Fragmentacja pakietów IP (IPv4 a IPv6) <a id="sec-9-4"></a>

[Uzupełnienie techniczne] Fragmentacja IP to proces dzielenia pakietu na mniejsze części (fragmenty), gdy jego rozmiar przekracza ograniczenie MTU na trasie.

- **Fragmentacja w IPv4:** Może być wykonana zarówno przez host nadawczy, jak i przez dowolny router pośredni na trasie (chyba że w nagłówku IPv4 ustawiono flagę DF = 1 – Don't Fragment). Każdy fragment otrzymuje własny nagłówek IPv4 z tym samym 16-bitowym polem Identification, odpowiednim przesunięciem Fragment Offset (wielokrotność 8 bajtów) oraz flagą MF = 1 (More Fragments) dla wszystkich fragmentów oprócz ostatniego (MF = 0). Składanie fragmentów (reassembly) odbywa się wyłącznie na hoście docelowym.

- **Fragmentacja w IPv6 oraz Path MTU Discovery (PMTUD):** W protokole IPv6 routery pośrednie NIGDY nie fragmentują pakietów. Jeśli pakiet jest zbyt duży dla kolejnego łącza, router odrzuca go i odsyła komunikat ICMPv6 Packet Too Big (Typ 2) zawierający MTU wąskiego gardła. Nadawca zmniejsza rozmiar pakietów dla tej sesji (mechanizm Path MTU Discovery) i ewentualnie fragmentuje je samodzielnie przy użyciu nagłówka rozszerzenia Fragment Header.

### Najważniejsze informacje do zapamiętania

- TCP zapewnia uporządkowany strumień i mechanizmy retransmisji, kontroli przepływu i przeciążeń podczas działającego połączenia.
- UDP przenosi datagramy bez ustanawiania połączenia i nie zapewnia samodzielnie retransmisji ani kolejności.
- MTU ogranicza rozmiar pakietu na łączu; IPv6 nie pozwala routerowi pośredniemu fragmentować pakietu.

### Pytania kontrolne

**1. Czy UDP gwarantuje dostarczenie datagramu?**

Odpowiedź: Nie. UDP nie potwierdza ani nie retransmituje utraconych datagramów. Jeśli aplikacja wymaga takiej niezawodności, musi zapewnić mechanizm wyżej albo użyć innego transportu.

**2. Co się dzieje, gdy pakiet IPv6 jest większy niż MTU kolejnego łącza?**

Odpowiedź: Router nie fragmentuje go. Wysyła ICMPv6 Packet Too Big, a nadawca powinien zmniejszyć rozmiar pakietu zgodnie z Path MTU Discovery; zablokowanie tych komunikatów może powodować trudne do wykrycia problemy.

## Warstwa aplikacji, system nazw domenowych (DNS) i protokół HTTP <a id="sec-10"></a>

### System nazw domenowych DNS (Domain Name System) <a id="sec-10-1"></a>

Hasło: [DNS](#term-dns). Konfigurację serwera BIND opisuje [następna podsekcja](#sec-10-1-1); port 53 zestawiono w [tabeli usług](#sec-9-3).

DNS (RFC 1034, RFC 1035) to hierarchiczna, rozproszona baza danych tłumacząca czytelne dla człowieka nazwy domenowe (FQDN – Fully Qualified Domain Name, np. www.uniwersytetradom.pl.) na adresy IPv4/IPv6 oraz przechowująca inne rekordy konfiguracyjne.

- **Hierarchia przestrzeni nazw DNS:** Na szczycie znajduje się korzeń drzewa – strefa główna Root (oznaczana kropką `.`). Istnieje 13 logicznych nazw serwerów root (A–M), obsługiwanych przez wiele geograficznie rozproszonych instancji; anycast kieruje zapytania do jednej z dostępnych instancji. Poniżej znajdują się domeny najwyższego poziomu TLD (Top-Level Domain: krajowe ccTLD jak .pl, .de oraz funkcjonalne gTLD jak .com, .org, .edu), następnie domeny drugiego poziomu (np. uniwersytetradom.pl) i subdomeny.

- **Rozwiązywanie nazw (rekurencyjne i iteracyjne):** Komputer klienta wysyła zapytanie rekurencyjne do lokalnego serwera DNS (Recursive Resolver, np. u operatora ISP lub 1.1.1.1 / 8.8.8.8). Jeśli resolver nie ma odpowiedzi w pamięci podręcznej (Cache, kontrolowanej przez parametr TTL rekordu), odpytuje iteracyjnie kolejne serwery: serwer Root zwraca referral do serwerów TLD (np. `.pl`), serwer TLD wskazuje serwery autorytatywne domeny, a jeden z nich zwraca żądany rekord.

| **Typ rekordu DNS** | **Pełna nazwa**       | **Przeznaczenie i przykład**                                                                                                                                                           |
| ------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A**               | Address (IPv4)        | Odwzorowuje nazwę domenową na 32-bitowy adres IPv4 (np. serwer.firma.pl -\> 192.0.2.10).                                                                                               |
| **AAAA**            | Quad-A Address (IPv6) | Odwzorowuje nazwę domenową na 128-bitowy adres IPv6 (np. serwer.firma.pl -\> 2001:db8::10).                                                                                            |
| **CNAME**           | Canonical Name        | Alias wskazujący na inną nazwę kanoniczną (np. www.firma.pl -\> serwer.firma.pl).                                                                                                      |
| **MX**              | Mail Exchanger        | Wskazuje serwery pocztowe odbierające pocztę dla danej domeny wraz z priorytetem (niższa liczba = wyższy priorytet).                                                                   |
| **NS**              | Name Server           | Wskazuje autorytatywne serwery DNS utrzymujące strefę danej domeny.                                                                                                                    |
| **PTR**             | Pointer               | Odwzorowanie odwrotne (Reverse DNS) – tłumaczy adres IP na nazwę domenową w strefach in-addr.arpa (IPv4) oraz ip6.arpa (IPv6).                                                         |
| **SOA**             | Start of Authority    | Rekord początkowy strefy zawierający podstawowy serwer NS, kontakt do administratora, numer seryjny strefy (Serial – 32-bitowa liczba, standardowo RRRRMMDDnn) oraz czasy odświeżania. |
| **TXT**             | Text Record           | Dowolny tekst wykorzystywany m.in. do weryfikacji własności domeny oraz zabezpieczeń poczty e-mail (SPF, DKIM, DMARC).                                                                 |

**Diagram 10.1-A — Rekurencyjne rozwiązywanie nazwy DNS.** <a id="fig-diagram-10-1-a-rekurencyjne-rozwi-zywanie-nazwy-dns"></a>

```mermaid
sequenceDiagram
  participant U as Stub resolver / host
  participant R as Resolver rekurencyjny
  participant Root as Serwer root
  participant TLD as Serwer TLD
  participant Auth as Serwer autorytatywny
  U->>R: Zapytanie rekurencyjne o A/AAAA
  R->>Root: Zapytanie iteracyjne
  Root-->>R: Wskazanie serwera TLD
  R->>TLD: Zapytanie iteracyjne
  TLD-->>R: Wskazanie serwera autorytatywnego
  R->>Auth: Zapytanie o rekord domeny
  Auth-->>R: Odpowiedź autorytatywna
  R-->>U: Odpowiedź (z cache na czas TTL)
```

#### BIND: nasłuch na interfejsie, zapytania i rekurencja <a id="sec-10-1-1"></a>

**BIND** (*Berkeley Internet Name Domain*) to popularna implementacja serwera DNS; proces serwera nazywa się zwykle `named`. Poprawny ping do maszyny nie potwierdza, że DNS odpowiada z sieci: proces może nasłuchiwać tylko na `127.0.0.1`, zapora może blokować port 53, a reguły serwera mogą odmawiać zapytań lub rekurencji. DNS używa UDP/53; pełna implementacja DNS musi obsługiwać także TCP/53, np. dla większych odpowiedzi ([RFC 7766](https://www.rfc-editor.org/rfc/rfc7766.html)). Porównaj [porty usług](#sec-9-3) i [diagnostykę warstwową](#sec-12-1).

| Ustawienie / stan                       | Co kontroluje                                                                         | Jak interpretować                                                                                                                                                            |
| --------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `listen-on`                             | Adresy IPv4 interfejsów, na których `named` przyjmuje zapytania.                      | `127.0.0.1` oznacza dostęp lokalny; `192.168.0.2` wiąże usługę z tym adresem; `any` oznacza wszystkie interfejsy IPv4; domyślne zachowanie zależy od konfiguracji i pakietu. |
| `allow-query`                           | Klientów, którzy mogą wysłać zapytanie do serwera.                                    | Nie włącza nasłuchu na interfejsie; ogranicza dostęp na poziomie konfiguracji BIND.                                                                                          |
| `recursion`                             | Czy serwer rozwiązuje zapytania rekurencyjnie dla klientów, odpytując dalsze serwery. | Dla resolvera sieci lokalnej zwykle `yes`; dla serwera autorytatywnego, który nie świadczy rekurencji, `no`.                                                                 |
| `allow-recursion` i `allow-query-cache` | Kto może korzystać z rekurencji i pamięci podręcznej.                                 | Ogranicz do zaufanej sieci lub hostów; otwarty resolver może zostać wykorzystany do odbitego i wzmacnianego ataku DDoS.                                                      |

Poniższy **przykład laboratoryjny** zakłada serwer `192.168.0.2/24` i zaufanych klientów z `192.168.0.0/24`. Ścieżka pliku zależy od dystrybucji; na Debianie/Ubuntu często zmienia się `/etc/bind/named.conf.options`, a na systemach z rodziny RHEL konfiguracja zwykle znajduje się w `/etc/named.conf`.

```conf
options {
    listen-on port 53 { 127.0.0.1; 192.168.0.2; };
    recursion yes;
    allow-query { localhost; 192.168.0.0/24; };
    allow-recursion { localhost; 192.168.0.0/24; };
    allow-query-cache { localhost; 192.168.0.0/24; };
};
```

Zakresy i interfejsy dopasuj do własnej topologii. Nie kopiuj tego przykładu do serwera publicznego bez sprawdzenia zapory i polityki dostępu. Domyślne wartości `listen-on`, `allow-query` i rekursji zależą od wersji BIND, dystrybucji oraz dostarczonego pliku konfiguracji; nie należy zakładać, że każdy Linux domyślnie słucha tylko lokalnie albo na wszystkich adresach.

Przydatna kolejność sprawdzeń:

1. Sprawdź składnię konfiguracji: `sudo named-checkconf`.
2. Sprawdź proces i gniazda: `systemctl status bind9` lub `systemctl status named`, następnie `sudo ss -luntp` i znajdź UDP/TCP na porcie 53 przy właściwym adresie.
3. Z klienta odpytaj konkretny serwer: `dig @192.168.0.2 example.com A`, a następnie wymuś TCP: `dig @192.168.0.2 example.com A +tcp`.
4. Zinterpretuj wynik: `REFUSED` zwykle wskazuje na politykę zapytań/rekurencji; timeout może wynikać z nasłuchu, zapory, trasy lub braku odpowiedzi. Sam wynik trzeba zestawić z `ss`, logami i przechwyceniem ruchu.

Nie każdy serwer DNS jest resolverem dla użytkowników. **Serwer autorytatywny** odpowiada za dane swojej strefy; **resolver rekurencyjny** wykonuje wyszukiwanie w imieniu klienta i może używać cache. Ustaw rekurencję tylko dla przewidzianych klientów. Otwarty resolver UDP może odbijać zapytania ze sfałszowanym adresem źródłowym i wysyłać większe odpowiedzi do ofiary; ograniczanie dostępu do rekursji opisuje [RFC 5358](https://www.rfc-editor.org/rfc/rfc5358.html), a składnię opcji dokumentacja [BIND 9](https://bind9.readthedocs.io/en/stable/reference.html).

### Przebieg połączenia HTTP/HTTPS krok po kroku \[Wykład\] <a id="sec-10-2"></a>

Gdy użytkownik wpisuje w przeglądarce adres strony internetowej (np. https://example.com), w stosie sieciowym zachodzi ściśle uporządkowana sekwencja zdarzeń obejmująca wszystkie warstwy:

- **1. Rozwiązanie nazwy domenowej (DNS – L7/L4):** System operacyjny sprawdza lokalny cache DNS i plik /etc/hosts. W przypadku braku wpisu wysyła zapytanie DNS (zazwyczaj UDP/53) o rekordy A/AAAA dla example.com.

- **2. Wyznaczenie trasy i adresu sąsiada (Routing L3 + ARP/NDP L2):** Stos IP sprawdza tablicę routingu; jeśli cel jest poza lokalnym prefiksem, pakiet trafia do bramy domyślnej. Dla IPv4 host rozwiązuje adres MAC bramy przez ARP, a dla IPv6 używa NDP/ICMPv6.

- **3. Nawiązanie transportu:** HTTP/1.1 i HTTP/2 zwykle korzystają z TCP (port 443 dla HTTPS, 80 dla HTTP) i rozpoczynają połączenie od 3-way handshake. HTTP/3 działa przez QUIC/UDP, więc nie wykonuje TCP handshake.

- **4. Uzgodnienie szyfrowania (TLS – dla HTTPS):** Przy HTTP/1.1 lub HTTP/2 TLS jest zwykle zestawiany nad TCP; przy HTTP/3 handshake TLS 1.3 jest przenoszony przez QUIC. Klient i serwer uzgadniają parametry kryptograficzne, serwer przedstawia certyfikat X.509, a strony uzgadniają klucze sesji.

- **5. Wymiana żądania i odpowiedzi HTTP (L7):** Klient wysyła zaszyfrowane żądanie (np. GET /index.html HTTP/1.1 z obowiązkowym nagłówkiem Host: example.com), a serwer zwraca status odpowiedzi (np. 200 OK; grupy kodów: 2xx – sukces, 3xx – przekierowanie, 4xx – błąd klienta jak 404 Not Found, 5xx – błąd serwera jak 502 Bad Gateway) wraz z kodem HTML strony.

- **6. Zakończenie lub podtrzymanie sesji:** Połączenie HTTP może być utrzymywane do kolejnych żądań. HTTP/1.1 i HTTP/2 są zwykle przenoszone przez TCP, natomiast HTTP/3 mapuje semantykę HTTP na QUIC/UDP. Nie zakładaj, że każda wersja HTTPS przechodzi ten sam handshake transportowy.

### Najważniejsze informacje do zapamiętania

- DNS mapuje nazwy na różne typy danych, w tym adresy IP; rozwiązywanie może korzystać z pamięci podręcznej i delegacji hierarchicznej.
- Typowa ścieżka do strony obejmuje DNS, transport, opcjonalne TLS i wymianę HTTP; HTTP/3 działa nad QUIC, a nie klasycznym TCP.
- Numer portu wskazuje usługę na hoście, ale sam otwarty port nie dowodzi poprawności aplikacji.

### Pytania kontrolne

**1. Jaka jest rola rekursywnego resolvera DNS?**

Odpowiedź: Resolver przyjmuje zapytanie klienta, sprawdza cache i w razie potrzeby odpytuje hierarchię DNS, aby uzyskać odpowiedź. Autorytatywny serwer odpowiada za dane swojej strefy.

**2. Czym różni się HTTPS od HTTP?**

Odpowiedź: HTTPS to HTTP przenoszony przez zabezpieczony kanał TLS, który zapewnia poufność i uwierzytelnienie serwera, a w określonych konfiguracjach także klienta. Sam HTTP nie szyfruje treści.

## Bezpieczeństwo sieciowe, NAT, Firewalle oraz praktyka inżynierska (NOC) <a id="sec-11"></a>

### Translacja adresów sieciowych NAT / PAT \[Tablica / notatki\] <a id="sec-11-1"></a>

Hasła: [NAT](#term-nat), [PAT](#term-pat).

NAT (Network Address Translation, RFC 3022) to mechanizm modyfikacji adresów IP (oraz numerów portów) w nagłówkach pakietów przechodzących przez router lub zaporę sieciową. Częstym zastosowaniem jest współdzielenie publicznych adresów IPv4 przez hosty sieci prywatnej. NAT jest translacją, a nie zamiennikiem zapory ani samodzielną gwarancją bezpieczeństwa.

- **Statyczny NAT (1:1):** Stałe odwzorowanie jednego prywatnego adresu IP na jeden publiczny adres IP (wykorzystywane np. do wystawienia wewnętrznego serwera WWW do internetu).

- **Dynamiczny NAT (N:M):** Dynamiczne przypisywanie wolnego publicznego adresu IP z określonej puli adresów na czas trwania sesji.

- **PAT / NAPT (Port Address Translation / IP Masquerade – N:1):** Najpopularniejsza forma translacji stosowana w routerach domowych i firmowych. Wiele hostów z sieci prywatnej korzysta jednocześnie z JEDNEGO publicznego adresu IP routera; router rozróżnia ich sesje poprzez przypisanie unikalnych zewnętrznych numerów portów źródłowych TCP/UDP w swojej tablicy translacji NAT.

**Przykład konfiguracji PAT (IP Masquerade) z tablicy [27.11]:**

```bash
# Włączenie przekazywania pakietów w jądrze Linux
sysctl -w net.ipv4.ip_forward=1

# Translacja źródłowa w tabeli nat, łańcuchu POSTROUTING
iptables -t nat -A POSTROUTING -s 192.168.100.0/26 -o eth0 -j MASQUERADE
```

> **Uwaga do przykładu z tablicy:** reguła używa źródła `192.168.100.0/26`, podczas gdy na schemacie topologii H1/H4 zapisano z maską `/24`. Nie wiadomo, czy to dwa niezależne przykłady, czy niespójność notatki; nie należy przenosić maski z tej reguły na hosty.

### Zapory sieciowe (Firewalle) i listy kontroli dostępu (ACL) <a id="sec-11-2"></a>

- **Listy kontroli dostępu ACL (Access Control Lists):** Uporządkowane zestawy reguł filtrujących ruch na interfejsach routerów i przełączników (na podstawie adresów źródłowych/docelowych IP, protokołów i portów). Reguły ACL przetwarzane są sekwencyjnie od góry do dołu do momentu pierwszego dopasowania (First Match), a na samym końcu każdej listy ACL znajduje się niejawna reguła blokująca cały pozostały ruch (Implicit Deny Any). Do definiowania podsieci w ACL używa się masek odwrotnych (Wildcard).

- **Firewall bezstanowy (Stateless) a stanowy (Stateful):** Filtr bezstanowy (np. klasyczna lista ACL) analizuje każdy pakiet w izolacji. Firewall stanowy (Stateful Inspection, np. Linux netfilter/iptables/nftables z modułem conntrack) śledzi stan całych połączeń w tablicy stanów (NEW, ESTABLISHED, RELATED) i automatycznie zezwala na ruch powrotny dla zainicjowanych i dozwolonych sesji.

- **NGFW oraz WAF \[Wykład\]:** NGFW (Next-Generation Firewall) łączy zaporę stanową z głęboką inspekcją pakietów w warstwie aplikacji (DPI), identyfikacją użytkowników, systemem IPS (Intrusion Prevention System) oraz filtrowaniem treści. WAF (Web Application Firewall) to wyspecjalizowana zapora chroniąca aplikacje HTTP/HTTPS przed atakami na warstwę aplikacji (np. SQL Injection, Cross-Site Scripting – XSS, CSRF).

### Bezpieczeństwo w warstwie 2: IEEE 802.1X oraz MACsec (802.1AE) \[Wykład\] <a id="sec-11-3"></a>

Standardowe szyfrowanie TLS lub IPsec zabezpiecza komunikację na wyższych warstwach, pozostawiając lokalne ramki warstwy 2 (oraz protokoły takie jak ARP, DHCP, STP czy LLDP) poza ochroną end-to-end. W infrastrukturze szkieletowej, centrach danych i sieciach korporacyjnych stosuje się parę komplementarnych standardów IEEE:

- **IEEE 802.1X (Port-Based Network Access Control):** Standard kontroli dostępu do sieci na poziomie portu przełącznika lub punktu dostępowego Wi-Fi (odpowiada na pytanie: KTO może podłączyć się do sieci?). Wykorzystuje protokół EAP (Extensible Authentication Protocol) oraz serwer uwierzytelniania RADIUS. Dopóki urządzenie (Supplicant) nie przejdzie autoryzacji na przełączniku (Authenticator), port pozostaje w stanie nieautoryzowanym i przepuszcza wyłącznie ramki uwierzytelniające EAPOL.

- **MACsec – IEEE 802.1AE (Media Access Control Security):** Standard kryptograficznej ochrony komunikacji w sieciach Ethernet bezpośrednio w warstwie 2 (odpowiada za POUFNOŚĆ i INTEGRALNOŚĆ ramek Ethernet na łączu hop-by-hop) \[Wykład\]. MACsec chroni łącze hop-by-hop i może zapewniać poufność oraz integralność ramek Ethernet. Dostępne algorytmy i ustawienia ochrony zależą od profilu standardu i implementacji; nie należy traktować jednej długości znacznika ICV ani jednego zestawu algorytmów jako uniwersalnych. Klucze mogą być uzgadniane przez MKA (MACsec Key Agreement), powiązany z IEEE 802.1X.

**IPsec a MACsec:** IPsec (*Internet Protocol Security*) chroni pakiety IP na warstwie 3, np. między hostami lub bramami VPN; w trybie tunelowym może przenosić chroniony pakiet IP wewnątrz nowego pakietu. IPsec może obejmować wiele przeskoków między punktami końcowymi, natomiast MACsec chroni ramki Ethernet na konkretnym łączu i jest zwykle kończony na bezpośrednio połączonych urządzeniach \[RFC 4301\].

### Praktyka eksploatacji sieci produkcyjnych: Okna serwisowe i NOC \[Wykład\] <a id="sec-11-4"></a>

W środowiskach produkcyjnych (np. zakłady przemysłowe pracujące w trybie 24/7, operatorzy telekomunikacyjni, banki) każda ingerencja w konfigurację lub okablowanie wiąże się z ryzykiem przestoju i strat finansowych:

- **Okno serwisowe (Maintenance Window):** Z góry zaplanowany i uzgodniony z klientami/biznesem przedział czasowy o najmniejszym obciążeniu (np. w godzinach nocnych 01:00–03:00 lub 02:00–06:00), przeznaczony na aktualizacje, restarty lub przebudowę sieci. Długość okna musi uwzględniać nie tylko samą czynność techniczną (np. przepięcie światłowodu trwa 10 sekund), ale także testy weryfikacyjne po zmianie oraz czas na ewentualne przywrócenie stanu poprzedniego.

- **Plan wdrożenia i plan wycofania (Rollback Plan):** Przed oknem serwisowym inżynierowie opracowują szczegółową procedurę krok po kroku wraz z analizą ryzyka oraz dokładnym planem wycofania zmian (rollback), na wypadek gdyby po restarcie lub zmianie konfiguracji usługi nie podniosły się prawidłowo \[Wykład\].

- **Planowe wyłączenie lub restart przełącznika:** Najpierw ustal, które hosty, uplinki, VLAN-y i usługi zależą od urządzenia oraz czy istnieje działająca ścieżka zapasowa. Uzgodnij okno serwisowe, poinformuj zainteresowanych, zapisz bieżącą konfigurację i przygotuj procedurę przywrócenia. Jeśli konfiguracja używa STP lub agregacji łączy, sprawdź wpływ wyłączenia na topologię i sąsiednie urządzenia; nie odłączaj w ciemno kilku aktywnych uplinków naraz. Po kontrolowanym wyłączeniu lub restarcie sprawdź stan portów, VLAN-y, sąsiedztwo i dostępność usług. Konkretna sekwencja komend zależy od producenta i modelu.

- **Nazwy urządzeń i dokumentacja:** Nadaj przełącznikom jednoznaczne, zgodne z planem nazwy (np. rola i numer urządzenia), a w dokumentacji powiąż nazwę z lokalizacją, portami i połączeniami. Nazwa ułatwia identyfikację w topologii i monitoringu, ale sama nie zmienia działania VLAN-u ani routingu.

- **NOC (Network Operations Center):** Centrum Zarządzania Siecią – wyspecjalizowany zespół inżynierów monitorujący infrastrukturę sieciową według zakresu i godzin pracy przyjętych w danej organizacji, zwykle z użyciem systemów NMS i narzędzi reagowania na awarie lub incydenty bezpieczeństwa.

- **Nowoczesna architektura centrów danych – Spine-Leaf i VXLAN \[Wykład\]:** W dużych centrach danych odchodzi się od klasycznego drzewa L2 z protokołem STP na rzecz topologii Spine-Leaf (każdy przełącznik dostępowy Leaf łączy się z każdym przełącznikiem szkieletowym Spine). Wszystkie połączenia między nimi pracują jako routowane łącza warstwy 3 (z routingiem dynamicznym BGP, OSPF lub IS-IS bez pętli STP), a elastyczne sieci wirtualne warstwy 2 realizowane są jako sieć nakładkowa (Overlay) przy użyciu protokołu VXLAN (Virtual Extensible LAN, RFC 7348), w którym 24-bitowy identyfikator VNI pozwala na utworzenie ok. 16,7 miliona odizolowanych sieci wirtualnych (wobec 4094 w tradycyjnym VLAN 802.1Q).

### Najważniejsze informacje do zapamiętania

- NAT tłumaczy adresy, a firewall filtruje ruch według reguł; translacja nie zastępuje kontroli dostępu.
- ACL, zapory stanowe i mechanizmy dostępu L2 powinny odpowiadać zagrożeniom i projektowi segmentacji.
- Zmiana w sieci produkcyjnej wymaga planu, okna serwisowego, oceny ryzyka i procedury wycofania.

### Pytania kontrolne

**1. Dlaczego sama reguła MASQUERADE nie wystarcza do zapewnienia routingu i bezpieczeństwa?**

Odpowiedź: MASQUERADE wykonuje translację źródłowego adresu w odpowiednim łańcuchu NAT. Nadal potrzebne są włączone przekazywanie pakietów, poprawne trasy oraz oddzielne reguły filtrowania, które określają dozwolony ruch.

**2. Jaka jest różnica między 802.1X i MACsec?**

Odpowiedź: 802.1X kontroluje, czy urządzenie może uzyskać dostęp do portu sieciowego. MACsec chroni ramki Ethernet na łączu przez uwierzytelnianie i szyfrowanie zgodnie z obsługiwanym profilem.

## Diagnostyka warstwowa sieci (metodyka L1 → L7) \[Wykład\] <a id="sec-12"></a>

Jedną z najważniejszych zasad przekazanych na wykładach jest prowadzenie diagnostyki sieciowej od najniższej warstwy modelu ISO/OSI ku górze: L1 → L2 → L3 → L4 → L5/L6 → L7. Rozpoczynanie diagnozy od polecenia ping (L3) lub badania aplikacji (L7) jest błędem metodycznym – jak wykazał prowadzący na przykładzie laboratorium z dwiema maszynami wirtualnymi VirtualBox oraz awarii klastra FortiGate, „wszystko może się pingować, a usługa i tak nie działa” (np. z powodu błędnego przypisania drugiego adresu IP na tym samym hoście lub problemu w L2) \[Wykład\].

### Metodyka diagnostyki od L1 do L7 <a id="sec-12-1"></a>

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Warstwa OSI</strong></th>
<th><strong>Przedmiot weryfikacji</strong></th>
<th><strong>Narzędzia diagnostyczne (Linux)</strong></th>
<th><strong>Kryterium poprawności / Typowe błędy</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Warstwa 1<br />
(Fizyczna)</strong></td>
<td>Stan fizyczny łącza, okablowanie, wkładki SFP, w maszynie wirtualnej: podłączenie wirtualnego kabla i tryb karty (Bridge / Internal Network).</td>
<td>ip link show<br />
ethtool eth0<br />
(ustawienia karty w VirtualBox/VMware)</td>
<td>Interfejs musi mieć flagi &lt;UP,LOWER_UP&gt; oraz stan state UP. Brak LOWER_UP lub Link detected: no oznacza uszkodzony kabel, wyłączony port na switchu lub odpięty kabel w VM.</td>
</tr>
<tr class="even">
<td><strong>Warstwa 2<br />
(Łącza danych)</strong></td>
<td>Poprawność adresów MAC (brak duplikatów), przynależność do właściwego VLAN-u, poprawne rozwiązywanie adresów w tablicy ARP.</td>
<td>ip link show<br />
ip neigh show (zastępuje arp -n)<br />
tcpdump -i eth0 arp</td>
<td>Po próbie komunikacji sprawdź wpis sąsiada (ip neigh) dla celu lokalnego lub bramy. Stan REACHABLE potwierdza niedawne potwierdzenie osiągalności, STALE oznacza wpis do ponownej weryfikacji, a INCOMPLETE/FAILED wskazuje problem z rozwiązaniem adresu sąsiada (np. zły VLAN, brak łącza lub filtrację).</td>
</tr>
<tr class="odd">
<td><strong>Warstwa 3<br />
(Sieciowa)</strong></td>
<td>Poprawność adresu IP, maski podsieci (czy oba hosty są w tej samej sieci!), bramy domyślnej i tablicy routingu.</td>
<td>ip addr show<br />
ip route show (ip r)<br />
ping 192.168.0.2<br />
traceroute -n &lt;IP&gt;</td>
<td>Oba hosty muszą mieć zgodne adresowanie (np. .2/29 i .10/29 leżą w RÓŻNYCH podsieciach!). Polecenie ping powinno zwrócić Echo Reply, jeśli cel odpowiada na ICMP. Destination Host Unreachable często wskazuje na brak trasy albo problem z rozwiązaniem sąsiada; sprawdź adres źródłowy komunikatu i tablicę routingu.</td>
</tr>
<tr class="even">
<td><strong>Warstwa 4<br />
(Transportowa)</strong></td>
<td>Czy proces serwera faktycznie nasłuchuje na właściwym porcie (TCP/UDP) oraz na właściwym adresie IP interfejsu (a nie tylko na 127.0.0.1); reguły zapory ogniowej.</td>
<td>ss -tulpn (zastępuje netstat -tulpn)<br />
iptables -L -v -n<br />
ufw status</td>
<td>Nasłuch na 127.0.0.1:53 obsługuje TYLKO ruch lokalny (zdalny klient nie połączy się!). Usługa musi nasłuchiwać na adresie interfejsu (np. 192.168.0.2:53) lub na wszystkich interfejsach (0.0.0.0:53 / :::53). Firewall nie może blokować portu.</td>
</tr>
<tr class="odd">
<td><strong>Warstwy 5–6<br />
(Sesji i prezentacji)</strong></td>
<td>Ustanowienie i utrzymanie sesji aplikacyjnej, negocjacja TLS, certyfikat serwera, szyfrowanie oraz zgodność formatu lub kodowania danych.</td>
<td>curl -v https://domena.pl<br />
openssl s_client -connect domena.pl:443 -servername domena.pl<br />
logi aplikacji</td>
<td>Błąd certyfikatu, negocjacji TLS, sesji albo formatu danych może uniemożliwić działanie usługi mimo poprawnej łączności IP i otwartego portu.</td>
</tr>
<tr class="even">
<td><strong>Warstwa 7<br />
(Aplikacji)</strong></td>
<td>Stan demona usługi, poprawność składni plików konfiguracyjnych, uprawnienia dostępu (ACL w samej aplikacji, np. allow-query w BIND).</td>
<td>systemctl status named<br />
named-checkconf<br />
dig @192.168.0.2 domena.pl<br />
curl -v http://...</td>
<td>Usługa uruchomiona (active running) nie zawsze odpowiada klientom – np. BIND może nasłuchiwać tylko na loopbackie albo odmawiać rekursji klientom spoza skonfigurowanej listy dostępu. Domyślne ustawienia zależą od pakietu i konfiguracji; patrz <a href="#sec-10-1-1">BIND: nasłuch i rekurencja</a>.</td>
</tr>
</tbody>
</table>

**Diagram 12.1-A — Metodyczna diagnostyka od warstwy fizycznej do aplikacji.** <a id="fig-diagram-12-1-a-metodyczna-diagnostyka-od-warstwy-fizycznej-do-aplikacji"></a>

```mermaid
flowchart TD
  A["L1 · łącze, zasilanie, interfejs"] --> B["L2 · VLAN, MAC, sąsiad / ARP"]
  B --> C["L3 · IP, maska, brama, trasa"]
  C --> D["L4 · port, nasłuch, firewall"]
  D --> E["L5–L6 · sesja, TLS, format danych"]
  E --> F["L7 · DNS, HTTP, konfiguracja usługi"]
  A -. problem .-> X["Zatrzymaj się na tej warstwie i zbierz dowody"]
  B -. problem .-> X
  C -. problem .-> X
  D -. problem .-> X
  E -. problem .-> X
  F -. problem .-> X
```

### Pytanie z wykładu: adresacja IP jest poprawna, ale ping nie działa — co sprawdzić? <a id="sec-12-2"></a>

Jeśli warstwy fizyczna i łącza działają, a adresy IP oraz maski są poprawne, sprawdź kolejno:

1. **Filtrowanie ICMP.** Zapora na hoście wysyłającym, docelowym albo po drodze może blokować żądanie `ICMP Echo Request` lub odpowiedź `ICMP Echo Reply`. Sprawdź reguły zapory, np. `iptables`/`ufw` w Linuksie lub zapory systemu Windows.

2. **Trasę powrotną.** Host docelowy może otrzymać żądanie, ale nie mieć bramy domyślnej albo trasy do hosta źródłowego. Przy routingu asymetrycznym odpowiedź może wracać inną drogą i zostać zablokowana.

3. **Konflikt adresów lub wpis ARP.** Sprawdź, czy adres IP nie jest używany przez inne urządzenie i czy tablica sąsiadów wskazuje właściwy adres MAC. W Linuksie pomogą `ip neigh`, `arping` oraz przechwycenie ruchu:

   ```bash
   ip neigh show
   sudo arping -I eth0 <adres_IP>
   sudo tcpdump -ni eth0 'icmp or arp'
   ```

   Zastąp `eth0` nazwą właściwego interfejsu. `arping` i filtr `arp` w `tcpdump` sprawdzają ruch ARP; filtr `icmp` pozwala zobaczyć żądania i odpowiedzi ping.

4. **Połączenie maszyn wirtualnych.** W VirtualBox sprawdź, czy obie maszyny są podłączone do tej samej sieci wewnętrznej i czy jej nazwa jest identyczna. W trybie NAT maszyny mogą być od siebie odizolowane; do komunikacji VM–VM użyj odpowiedniej wspólnej sieci, np. NAT Network.

### Laboratorium sieciowe w Linuxie: plan pracy i testy usług <a id="sec-12-3"></a>

Sylabus przewiduje pracę w Linuxie z adresacją, filtrowaniem pakietów, DNS, serwerami WWW Apache2/Nginx, współdzieleniem zasobów i szyfrowaną administracją zdalną. Poniższy plan łączy te zadania z narzędziami diagnostycznymi opisanymi wyżej. Dokładne nazwy interfejsów, pakietów i usług zależą od dystrybucji oraz konfiguracji laboratorium.

> [!WARNING]
> Zmiany adresacji i zapory wykonuj w przeznaczonej do tego maszynie wirtualnej. Przy pracy zdalnej reguła blokująca ruch może odciąć sesję administracyjną; przed ćwiczeniem filtracji zapewnij dostęp przez konsolę VM i zanotuj sposób przywrócenia konfiguracji.

#### Kolejność ćwiczenia

1. **Zapisz topologię i punkt wyjścia.** Zanotuj interfejsy, adresy, maski, bramę, DNS, VLAN i hosty testowe. Zbierz stan poleceniami `ip -br link`, `ip -br addr`, `ip route` i `ip neigh`.
2. **Skonfiguruj adresację zgodnie z instrukcją laboratorium.** Weryfikuj interfejs, prefiks i trasę po każdej zmianie. Przykład poniżej używa adresu dokumentacyjnego; nie zapewni on łączności poza siecią laboratoryjną:
   ```bash
   sudo ip addr add 192.0.2.10/24 dev enp0s3
   sudo ip link set enp0s3 up
   ip -br addr show dev enp0s3
   ip route
   ```
   Usuń testowy adres po ćwiczeniu poleceniem `sudo ip addr del 192.0.2.10/24 dev enp0s3`, jeśli został dodany tymczasowo.
3. **Sprawdź połączenie i rozwiązywanie nazw.** Najpierw sprawdź bramę i host docelowy, a potem wykonaj zapytanie do wskazanego serwera DNS: `dig @192.0.2.53 example.test A`. Domeny i adresy muszą odpowiadać konfiguracji laboratorium; `example.test` jest przykładową nazwą testową.
4. **Sprawdź usługę WWW.** Ustal, czy używana jest usługa `apache2` lub `nginx`, sprawdź jej stan przez `systemctl status apache2` albo `systemctl status nginx`, port nasłuchu przez `ss -lntp`, a odpowiedź przez `curl -I http://127.0.0.1/`. Test z drugiego hosta potwierdza również trasę i reguły zapory.
5. **Sprawdź współdzielenie zasobów.** Ustal z prowadzącym, czy ćwiczenie używa SMB/Samba czy NFS. Dla SMB można sprawdzić widoczne udziały narzędziem `smbclient -L //adres-serwera -U użytkownik`; dostęp do konkretnego zasobu zależy od uprawnień nadanych na serwerze.
6. **Przetestuj szyfrowaną administrację zdalną.** Po sprawdzeniu, że usługa SSH działa i firewall dopuszcza połączenie, użyj `ssh użytkownik@adres-serwera`. SFTP może służyć do bezpiecznego transferu plików: `sftp użytkownik@adres-serwera`. Nie myl SFTP z FTP.
7. **Zbadaj filtrację pakietów.** Najpierw odczytaj aktywny zestaw reguł (`sudo nft list ruleset` lub `sudo iptables -S` — zależnie od systemu), ustal politykę domyślną i dopuszczane połączenia, a następnie porównaj wynik testu usługi przed i po zmianie. W sprawozdaniu wskaż, która reguła dopuściła lub zablokowała dany ruch.
8. **Udokumentuj dowody i przywróć stan.** Zapisz polecenia, wyniki, adresy i wnioski. Usuń tymczasowe adresy i reguły zgodnie z instrukcją prowadzącego oraz potwierdź, że usługi potrzebne w laboratorium nadal działają.

Wynik każdego ćwiczenia warto zapisać jako: **cel → topologia i konfiguracja → polecenia → obserwacja → wniosek → ograniczenia**. Pojedynczy udany ping nie potwierdza działania DNS, WWW ani współdzielenia zasobów; każdą usługę testuj jej własnym protokołem.

### Najważniejsze informacje do zapamiętania

- Diagnozuj od warstwy fizycznej ku aplikacji, ale wracaj do wcześniejszych warstw, jeśli nowe wyniki wskazują na problem niżej.
- `ip`, `ip neigh`, `ip route`, `ss`, `dig`, `ping`, `tracepath` i `tcpdump` badają różne elementy działania sieci.
- Odpowiedź z jednej warstwy nie dowodzi sprawności całej usługi; sprawdzaj właściwy serwer, port, nazwę i ścieżkę.

### Pytania kontrolne

**1. Dlaczego działający ping nie wystarcza, aby stwierdzić, że działa DNS?**

Odpowiedź: Ping może dotrzeć do adresu IP niezależnie od tego, czy nazwa rozwiązuje się poprawnie. DNS należy sprawdzić osobno, np. `dig nazwa.example`, a następnie przetestować właściwy port i usługę.

**2. Jak rozróżnić problem z trasą od problemu z usługą nasłuchującą?**

Odpowiedź: Najpierw sprawdź adresy i trasy (`ip addr`, `ip route`, `ip neigh`) oraz osiągalność kolejnych przeskoków. Potem sprawdź, czy proces nasłuchuje (`ss -lntup`) i czy zapora dopuszcza połączenie. Na końcu przetestuj żądanie aplikacyjne i przechwyć ruch, jeśli przyczyna nadal niejasna.

## Słownik najważniejszych pojęć, skrótów i protokołów <a id="sec-13"></a>

Każde hasło ma własną podsekcję. Krótka definicja prowadzi do rozdziału, w którym temat jest omówiony szerzej. Najważniejsze skróty z OSPF, BGP i IPv6 mają dodatkowe podsekcje w rozdziale 8 lub 6.

### ACL <a id="term-access-control-list"></a> <a id="sec-13-1"></a>

**Access Control List.** Lista reguł filtrujących pakiety lub prefiksy tras według warunków takich jak adres, protokół i port. Szczegóły: [ACL i filtry tras BGP](#sec-8-3-6-6) oraz [firewall](#sec-11-2).

### ARP <a id="term-arp"></a> <a id="sec-13-2"></a>

**Address Resolution Protocol.** Protokół IPv4, który w lokalnym segmencie pomaga ustalić adres MAC odpowiadający adresowi IPv4. [Więcej o ARP i NDP](#sec-4-4).

### AS <a id="term-as"></a> <a id="sec-13-3"></a>

**Autonomous System.** Zbiór sieci IP zarządzanych według wspólnej polityki routingu. [Więcej](#sec-8-3-5-1).

### ASN <a id="term-asn"></a> <a id="sec-13-4"></a>

**Autonomous System Number.** Numer identyfikujący system autonomiczny w BGP; może być publiczny albo prywatny. [Więcej](#sec-8-3-5-2).

### BGP <a id="term-bgp"></a> <a id="sec-13-5"></a>

**Border Gateway Protocol.** Protokół routingu między systemami autonomicznymi oparty na ścieżce i politykach; standardowo używa TCP/179. [Więcej](#sec-8-3-5).

### BPDU <a id="term-bpdu"></a> <a id="sec-13-6"></a>

**Bridge Protocol Data Unit.** Ramka kontrolna używana przez STP i pokrewne protokoły do wymiany informacji o topologii L2. [Więcej o STP](#sec-5-5).

### CAM <a id="term-cam"></a> <a id="sec-13-7"></a>

**Content Addressable Memory.** Rodzaj pamięci używanej w przełącznikach do szybkiego wyszukiwania wpisów; potocznie nazwą CAM określa się też tablicę MAC. [FDB](#term-fdb) opisuje same wpisy i ich znaczenie.

### FDB <a id="term-fdb"></a> <a id="sec-13-8"></a>

**Forwarding Database.** Tablica przełącznika wiążąca adres MAC i VLAN z portem wyjściowym. [Więcej o uczeniu i przekazywaniu ramek](#sec-5-1).

### CIDR <a id="term-cidr"></a> <a id="sec-13-9"></a>

**Classless Inter-Domain Routing.** Bezklasowy zapis prefiksu sieci, np. `/24`, określający liczbę bitów części sieciowej adresu. [Więcej](#sec-6-3).

### CRC <a id="term-crc"></a> <a id="sec-13-10"></a>

**Cyclic Redundancy Check.** Algorytm wykrywania błędów używany m.in. do obliczenia kontrolnej wartości FCS ramki Ethernet. [FCS i ramka](#sec-4-1-1).

### FCS <a id="term-fcs"></a> <a id="sec-13-11"></a>

**Frame Check Sequence.** Pole kontrolne na końcu ramki Ethernet, zawierające wynik CRC do wykrywania przekłamań transmisji. [Więcej](#sec-4-1-1).

### CSMA/CD <a id="term-csmacd"></a> <a id="sec-13-12"></a>

**Carrier Sense Multiple Access with Collision Detection.** Historyczna metoda współdzielenia medium Ethernet z wykrywaniem kolizji; nie jest normalnym mechanizmem nowoczesnych łączy full-duplex. [Więcej](#sec-5-2).

### DHCP <a id="term-dhcp"></a> <a id="sec-13-13"></a>

**Dynamic Host Configuration Protocol.** Protokół automatycznego przydzielania konfiguracji IP, maski, bramy i serwerów DNS. [Więcej o DHCP i SLAAC](#sec-7-3).

### DNS <a id="term-dns"></a> <a id="sec-13-14"></a>

**Domain Name System.** Hierarchiczny system nazw przechowujący m.in. rekordy adresów, serwerów pocztowych i delegacji. [Więcej](#sec-10-1).

### EtherType <a id="term-ethertype"></a> <a id="sec-13-15"></a>

**Ethernet Type Field.** Dwubajtowe pole ramki Ethernet II identyfikujące protokół przenoszony w polu danych, np. IPv4 `0x0800`, ARP `0x0806` lub IPv6 `0x86DD`. [Więcej oraz TPID](#sec-4-1-3).

### FIB <a id="term-fib"></a> <a id="sec-13-16"></a>

**Forwarding Information Base.** Tablica używana przy przekazywaniu pakietów, zwykle tworzona na podstawie wybranych tras z RIB. [Więcej o tablicy routingu](#sec-8-2).

### ICMP <a id="term-icmp"></a> <a id="sec-13-17"></a>

**Internet Control Message Protocol.** Protokół komunikatów diagnostycznych i błędów IP; korzystają z niego m.in. ping i część odmian traceroute. [Więcej](#sec-7-1).

### IGMP <a id="term-igmp"></a> <a id="sec-13-18"></a>

**Internet Group Management Protocol.** Protokół IPv4 używany do sygnalizowania członkostwa hosta w grupie multicastowej. [Więcej](#sec-7-2).

### IPsec <a id="term-ipsec"></a> <a id="sec-13-19"></a>

**Internet Protocol Security.** Zestaw mechanizmów ochrony pakietów IP, używany m.in. w VPN host–host i brama–brama. [Porównanie z MACsec](#sec-11-3).

### MAC <a id="term-mac"></a> <a id="sec-13-20"></a>

**Media Access Control.** Adres warstwy łącza, zwykle 48-bitowy EUI-48 w Ethernet; może być globalnie lub lokalnie administrowany. [Więcej](#sec-4-3).

### MACsec <a id="term-macsec"></a> <a id="sec-13-21"></a>

**Media Access Control Security.** Standard ochrony ramek Ethernet na łączu warstwy 2; zakres szyfrowania zależy od konfiguracji. [Porównanie z IPsec](#sec-11-3).

### MPLS <a id="term-mpls"></a> <a id="sec-13-22"></a>

**Multiprotocol Label Switching.** Technika przekazywania ruchu w domenie operatora na podstawie etykiet. [Więcej](#sec-8-4-1).

### MSS <a id="term-mss"></a> <a id="sec-13-23"></a>

**Maximum Segment Size.** Maksymalny rozmiar danych TCP w segmencie, bez nagłówków IP i TCP. [Więcej o narzucie](#sec-3-3) i [TCP](#sec-9-1-1).

### MTU <a id="term-mtu"></a> <a id="sec-13-24"></a>

**Maximum Transmission Unit.** Maksymalny rozmiar pakietu warstwy sieciowej, który łącze może przenieść w jednej ramce bez fragmentacji. [Więcej](#sec-4-2).

### NAT <a id="term-nat"></a> <a id="sec-13-25"></a>

**Network Address Translation.** Translacja adresów IP w pakietach przechodzących przez router lub zaporę. [Więcej o NAT i PAT](#sec-11-1).

### PAT <a id="term-pat"></a> <a id="sec-13-26"></a>

**Port Address Translation.** Odmiana translacji, która rozróżnia wiele połączeń także za pomocą numerów portów transportowych. [Więcej](#sec-11-1).

### NDP <a id="term-ndp"></a> <a id="sec-13-27"></a>

**Neighbor Discovery Protocol.** Mechanizm IPv6 oparty na ICMPv6, obejmujący m.in. ustalanie sąsiadów i wykrywanie routerów; zastępuje część funkcji ARP. [Więcej](#sec-4-4).

### NGFW <a id="term-ngfw"></a> <a id="sec-13-28"></a>

**Next-Generation Firewall.** Klasa zapór łączących filtrowanie stanowe z dodatkowymi funkcjami inspekcji lub ochrony aplikacji; zestaw funkcji zależy od produktu. [Więcej](#sec-11-2).

### NOC <a id="term-noc"></a> <a id="sec-13-29"></a>

**Network Operations Center.** Zespół lub centrum operacyjne monitorujące i obsługujące sieć. [Więcej o zmianach i pracy operatorskiej](#sec-11-4).

### OSPF <a id="term-ospf"></a> <a id="sec-13-30"></a>

**Open Shortest Path First.** Wewnętrzny protokół routingu stanu łącza, który buduje bazę stanu łączy i oblicza trasy algorytmem SPF. [Więcej](#sec-8-3-1).

### PDU <a id="term-pdu"></a> <a id="sec-13-31"></a>

**Protocol Data Unit.** Jednostka danych obsługiwana przez daną warstwę, np. ramka na L2, pakiet IP na L3, segment TCP lub datagram UDP na L4. [Więcej](#sec-3-1).

### RFC <a id="term-rfc"></a> <a id="sec-13-32"></a>

**Request for Comments.** Seria publikacji technicznych i standardów internetowych. Samo RFC nie zawsze jest standardem; dokument może mieć także status informacyjny. [Więcej](#sec-1-2).

### RSTP <a id="term-rstp"></a> <a id="sec-13-33"></a>

**Rapid Spanning Tree Protocol.** Szybszy wariant drzewa rozpinającego ograniczający pętle w sieci przełączanej. [Więcej o rodzinie STP](#sec-5-5).

### SFD <a id="term-sfd"></a> <a id="sec-13-34"></a>

**Start Frame Delimiter.** Znacznik wskazujący początek ramki Ethernet po preambule; bajt SFD to `0xD5`. [Więcej](#sec-4-1-1).

### STP <a id="term-stp"></a> <a id="sec-13-35"></a>

**Spanning Tree Protocol.** Rodzina protokołów tworzących logiczną topologię bez pętli w nadmiarowo połączonej sieci L2. [Więcej](#sec-5-5).

### VLAN <a id="term-vlan"></a> <a id="sec-13-36"></a>

**Virtual Local Area Network.** Logicznie wydzielona domena rozgłoszeniowa warstwy 2, zwykle przenoszona między urządzeniami tagiem IEEE 802.1Q. [Więcej](#sec-5-4).

### VPLS <a id="term-vpls"></a> <a id="sec-13-37"></a>

**Virtual Private LAN Service.** Usługa L2 VPN, która może emulować sieć Ethernet łączącą lokalizacje przez sieć operatora. [Więcej](#sec-8-4-2).

### VXLAN <a id="term-vxlan"></a> <a id="sec-13-38"></a>

**Virtual Extensible LAN.** Tunelowanie ramek L2 przez sieć IP/UDP z użyciem 24-bitowego identyfikatora VNI. [Więcej](#sec-8-4-4).

### WAF <a id="term-waf"></a> <a id="sec-13-39"></a>

**Web Application Firewall.** Zapora aplikacyjna przeznaczona do inspekcji i ochrony ruchu WWW, np. HTTP. [Więcej](#sec-11-2).

### Unicast <a id="term-unicast"></a> <a id="sec-13-40"></a>

**Unicast.** Sposób adresowania jeden-do-jednego. [Więcej o unicast IPv4](#sec-6-2-1).

### Broadcast <a id="term-broadcast"></a> <a id="sec-13-41"></a>

**Broadcast.** Wysłanie komunikatu do hostów w lokalnej domenie rozgłoszeniowej; routery nie przekazują ograniczonego broadcastu IPv4. [Więcej](#sec-6-2-2).

### Multicast <a id="term-multicast"></a> <a id="sec-13-42"></a>

**Multicast.** Dostarczanie ruchu do odbiorców należących do wybranej grupy, a nie do wszystkich hostów. [Więcej](#sec-6-2-3).

## Najważniejsze informacje i zagadnienia do powtórki <a id="sec-14"></a>

Poniższy zestaw syntetyzuje zagadnienia wymienione w sylabusie oraz powracające w dostępnych notatkach i transkrypcjach. Pomaga w powtórce, ale nie jest gwarantowaną listą pytań egzaminacyjnych:

### Samodzielne opracowanie zagadnień wskazanych na wykładach

Poniższe podrozdziały rozwijają zagadnienia oznaczone w materiałach jako wymagające samodzielnej lektury. Obejmują również dopowiedzenia z `ADD3`, w tym interpretację szkiców BGP, poprawność podsieci oraz ekonomię połączeń operatorskich. Rysunki są poglądowe; adresy dokumentacyjne i przykładowe ASN nie opisują rzeczywistej sieci.

#### Warstwa fizyczna, logiczne interfejsy i VLAN

**Interfejs fizyczny** to port urządzenia i jego medium, np. port Ethernet oraz kabel światłowodowy. **Interfejs logiczny** może być podinterfejsem VLAN, SVI/IRB, interfejsem tunelowym albo logicznym punktem końcowym usługi. Jeden port fizyczny może przenosić wiele odseparowanych logicznych sieci. Stan „link up” potwierdza warstwę fizyczną, ale nie dowodzi poprawnej konfiguracji VLAN-u, adresacji IP, routingu ani sąsiedztwa.

**Diagram 14-A — Od portu access przez trunk do bram VLAN.** <a id="fig-diagram-14-a-od-portu-access-przez-trunk-do-bram-vlan"></a>

```mermaid
flowchart LR
  C[Host] -->|ramki access: bez tagu na brzegu| SW[Przełącznik]
  SW -->|trunk: VLAN 10 i VLAN 20 z tagami 802.1Q| R[Router lub switch L3]
  R -->|interfejs logiczny VLAN 10| A[Podsieć A]
  R -->|interfejs logiczny VLAN 20| B[Podsieć B]
```

Port access przypisuje urządzenie końcowe do jednego VLAN-u. Trunk przenosi wiele VLAN-ów, zwykle oznaczając ramki tagiem 802.1Q. QinQ (802.1ad/provider bridging) dodaje zewnętrzny tag operatora do ramki z tagiem klienta, aby wiele sieci klienta przewieźć przez sieć dostawcy. Dodatkowe tagi zwiększają rozmiar ramki; wszystkie porty i urządzenia na ścieżce muszą obsługiwać wymagane MTU. Dwie różne podsieci IP nie komunikują się przez sam switch L2: potrzebują bramy L3 i jawnej polityki routingu/filtracji.

| Pojęcie | Co opisuje                             | Czego samo nie gwarantuje                                           |
| ------- | -------------------------------------- | ------------------------------------------------------------------- |
| Link up | Nośną i warstwę fizyczną               | Zgodności VLAN, IP ani działania usługi                             |
| VLAN    | Oddzielną domenę rozgłoszeniową L2     | Izolacji routowanej, jeśli istnieje dozwolona brama między VLAN-ami |
| Trunk   | Przenoszenie wielu VLAN-ów przez łącze | Że po obu stronach dozwolono te same VLAN-y                         |
| QinQ    | Zagnieżdżone tagi klienta i operatora  | Nieograniczonego MTU; tagi dodają narzut                            |

#### Jak router wybiera trasę: prefiks, metryka, AD i zbieżność

Router najpierw wybiera **najbardziej szczegółową pasującą trasę** (Longest Prefix Match). Dopiero przy równoważnych trasach do tego samego prefiksu porównuje preferencję źródła i metrykę zgodnie z implementacją. Metryka porównuje kandydatów wewnątrz danego protokołu, np. koszt OSPF. Administrative Distance (AD) jest umowną preferencją źródła trasy w danym systemie operacyjnym routera; nie jest częścią protokołu IP ani wspólną miarą porównywaną między różnymi producentami. Konkretne wartości AD są zależne od platformy.

**Zbieżność (convergence)** to czas i proces, w którym routery po zmianie topologii aktualizują informacje i uzgadniają użyteczne trasy. Detekcja awarii, propagacja aktualizacji, obliczenia oraz instalacja wpisów zajmują czas. Krótka zbieżność zmniejsza przerwę, ale agresywne timery mogą powodować fałszywe wykrywanie awarii. Trasa zapasowa pomaga tylko wtedy, gdy jest poprawna, dopuszczona przez politykę i może zostać zainstalowana.

**Diagram 14-B — Kolejność wyboru i instalacji tras w routerze.** <a id="fig-diagram-14-b-kolejno-wyboru-i-instalacji-tras-w-routerze"></a>

```mermaid
flowchart TD
  P[Pakiet do celu] --> L{Pasujące prefiksy}
  L -->|różna długość| M[Wybierz najdłuższy prefiks]
  L -->|ten sam prefiks z wielu źródeł| A[Porównaj preferencję źródła, np. AD]
  A --> Q[Wybierz trasę według reguł systemu]
  M --> F[Przekaż do next hop / interfejsu]
  Q --> F
```

#### OSPF: obszary, role, sąsiedztwo i koszt

OSPF jest protokołem stanu łącza. Routery w obszarze rozsyłają informacje LSA, budują wspólną bazę stanu łączy (LSDB), a następnie obliczają najkrótsze ścieżki algorytmem SPF. Zwykła droga od sąsiada do pełnej wymiany obejmuje stany Down, Init, 2-Way, ExStart, Exchange, Loading i Full; nie każda para routerów musi przejść do Full (na sieci broadcast routery niebędące DR/BDR mogą pozostać w 2-Way).

| Rola/pojęcie         | Znaczenie                                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| Area 0               | Szkielet OSPF; pozostałe obszary łączy się z nim zgodnie z regułami projektu                           |
| ABR                  | Router brzegowy obszaru, utrzymuje interfejsy w różnych obszarach i wymienia informacje między nimi    |
| ASBR                 | Router wprowadzający do OSPF trasy zewnętrzne, np. z BGP lub routingu statycznego, przez redystrybucję |
| DR / BDR             | Na sieci wielodostępowej ograniczają liczbę relacji wymiany; BDR przejmuje rolę po awarii DR           |
| Cost                 | Metryka OSPF; suma kosztów interfejsów na trasie, wyznaczana według konfiguracji/implementacji         |
| Neighbor / adjacency | Sąsiadstwo wykryte przez Hello / pełna synchronizacja LSDB; terminy nie są równoważne                  |

OSPFv2 używa IP protocol number 89 (nie portu TCP/UDP) i adresów multicast `224.0.0.5` (AllSPFRouters) oraz `224.0.0.6` (AllDRouters) w typowej sieci IPv4. Parametry Hello/Dead, area ID, typ sieci, uwierzytelnianie i zgodność MTU wpływają na utworzenie sąsiedztwa. `mtu-ignore` w wybranych systemach pomija część kontroli MTU podczas synchronizacji, ale nie naprawia zbyt małego MTU na ścieżce i może ukryć problem, który ujawni się przy przesyłaniu większych pakietów.

Przykład z tablicy RT1–RT3–RT5: przez zwykłe łącza routowane RT1 może otrzymać trasę do sieci RT5 przez RT3, ale nie staje się przez to bezpośrednim sąsiadem OSPF RT5. Jeśli VPLS lub inna usługa L2 umieści interfejsy RT1 i RT5 w tej samej domenie rozgłoszeniowej, bezpośrednie Hello może być możliwe; nadal muszą zgadzać się parametry OSPF, adresacja i MTU. Sama nazwa „MPLS” nie oznacza wspólnego L2.

#### BGP: domeny, sesja, atrybuty i filtry

System autonomiczny (AS) to domena routingu zarządzana według wspólnej polityki zewnętrznego routingu; ASN jest jej numerem. **eBGP** łączy różne AS, a **iBGP** rozprowadza trasy BGP wewnątrz jednego AS. Historyczny protokół o nazwie EGP jest czym innym niż współczesna kategoria protokołów między AS. Sesja BGP działa zwykle przez TCP/179. Router ID identyfikuje uczestnika protokołu, a adres sąsiada wskazuje osiągalny endpoint TCP — to odrębne wartości.

| Element                          | Funkcja                                                                                             | Typowe pułapki                                                           |
| -------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| LOCAL_PREF                       | Wybór wyjścia z własnego AS; wyższa wartość jest zwykle preferowana                                 | Nie jest zwykle wysyłany do sąsiada eBGP                                 |
| AS_PATH                          | Historia ASN przechodzących przez ogłoszenie i podstawowy mechanizm wykrywania pętli                | Krótsza ścieżka nie zawsze wygrywa z lokalną polityką                    |
| MED                              | Sugestia sąsiedniemu AS, którym wejściem kierować ruch; zwykle niższy jest lepszy                   | Zakres porównania zależy od konfiguracji                                 |
| Community                        | Etykieta do grupowania tras i stosowania polityk                                                    | Sama etykieta nie ma skutku, dopóki operator nie przypisze jej znaczenia |
| ACL / prefix-list / route policy | Filtruje ruch albo ogłoszenia tras (zależnie od typu listy)                                         | ACL pakietów nie należy mylić z filtrem prefiksów BGP                    |
| Bogon                            | Adres/prefiks lub ASN z zakresu specjalnego, nieprzydzielonego bądź niedozwolonego w danej polityce | Lista wymaga aktualizacji i świadomego zakresu                           |

Każda sesja ma dwa niezależne kierunki kontroli: **IMPORT** decyduje, które otrzymane ogłoszenia zaakceptować, a **EXPORT** — które wysłać sąsiadowi. Bez jawnego eksportu nie wolno zakładać, że trasy będą bezpiecznie rozgłaszane; RFC 8212 określa domyślne zachowanie eBGP bez skonfigurowanej polityki. Limity prefiksów, filtry prefiksów i AS_PATH, kontrola źródła, zgodność z umową i monitorowanie pomagają zapobiegać wyciekom. RFC 9234 definiuje role sąsiedztwa BGP oraz atrybut OTC jako dodatkowe narzędzia ograniczania/wykrywania części wycieków; nie zastępują one kompletnej polityki.

RPKI Origin Validation sprawdza, czy origin ASN i maksymalna długość prefiksu zgadzają się z ROA. Wynik `Valid`, `Invalid` albo `NotFound` dotyczy pochodzenia prefiksu, a nie prawdziwości całej ścieżki AS_PATH. ASPA ma wspierać walidację relacji dostawców i ścieżki; na dzień 12.12.2026 [profil ASPA jest aktywnym Internet-Draftem w ocenie IESG](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/), nie opublikowanym RFC — status może się zmienić. Nie jest to więc gwarancja prawidłowości całej trasy.

**Diagram 14-C — Polityka BGP: odbiór, walidacja, wybór i eksport tras.** <a id="fig-diagram-14-c-polityka-bgp-odbi-r-walidacja-wyb-r-i-eksport-tras"></a>

```mermaid
flowchart LR
  N[Sąsiad] -->|UPDATE| I[IMPORT: filtr, RPKI, limity]
  I --> R[RIB BGP: kandydaci]
  R --> B[Wybór trasy i instalacja]
  O[Prefiksy własne i dozwolone] --> E[EXPORT: polityka dla sąsiada]
  B --> E
  E -->|dozwolone UPDATE| N
```

#### Tranzyt, peering, IXP i koszty połączenia

**Tranzyt IP** daje klientowi osiągalność przez sieć operatora do dalszej części Internetu; dostawca zwykle przekazuje pełną tablicę, trasę domyślną albo uzgodniony zestaw tras. **Peering** to wymiana ruchu między sieciami, najczęściej do ich własnych klientów i prefiksów, bez automatycznego zapewnienia globalnej osiągalności. **IXP** (punkt wymiany ruchu) dostarcza wspólną infrastrukturę L2 i często route server, który ułatwia zestawianie wielu sesji. Samo podłączenie do IXP nie daje tranzytu do całego Internetu: potrzebne są sesje/umowy z uczestnikami lub osobny dostawca tranzytu.

**Diagram 14-D — Relacje tranzytu, peeringu i punktu IXP.** <a id="fig-diagram-14-d-relacje-tranzytu-peeringu-i-punktu-ixp"></a>

```mermaid
flowchart LR
  C[Sieć klienta] -->|tranzyt: globalna osiągalność według umowy| T[Operator tranzytowy]
  C <-->|peering: uzgodnione prefiksy| P[Sieć równorzędna]
  C -->|port i transport| X[IXP / switch L2]
  X <-->|sesja BGP| P
  X <-->|sesja BGP| Q[Inny uczestnik]
```

Koszt usługi nie sprowadza się do „ceny BGP”. Wypowiedzi w `ADD3/srt2/siec5.txt` wymieniają modele opłat za przepustowość/transit, port IXP, transport i dosył (backhaul), kolokację, routery/licencje, przełączniki, energię, chłodzenie, obsługę i redundancję. Kwoty z transkrypcji są zniekształcone lub zależne od czasu, lokalizacji i umowy, więc nie należy traktować ich jako aktualnego cennika.

| Składnik               | Co kupuje operator/klient                                                  | Pytanie projektowe                                                  |
| ---------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Transit / capacity     | Dostęp do sieci dostawcy, często rozliczany wg przepustowości/modelu umowy | Czy potrzebny jest full feed, default, czy zestaw ograniczony?      |
| IXP                    | Port w punkcie wymiany, a czasem dodatkowe opłaty członkowskie             | Czy docelowe sieci są obecne i czy zestawimy z nimi sesje?          |
| Transport / backhaul   | Łącze do operatora lub IXP                                                 | Jaka jest trasa, opóźnienie, przepustowość i niezależność fizyczna? |
| Kolokacja i sprzęt     | Miejsce, zasilanie, routery, optyka, licencje i utrzymanie                 | Czy urządzenie obsłuży tablicę tras i ruch po awarii?               |
| Redundancja i personel | Drugie niezależne ścieżki, monitoring i obsługa                            | Czy awarie wspólnego kanału, budynku lub dostawcy są wyeliminowane? |

#### Weryfikacja schematów `ADD3`: co da się wywnioskować

Rysunek topologii trzeba czytać w warstwach: najpierw fizyczne połączenie, potem segment/VLAN i adresacja IP, następnie osiągalność sąsiadów, sesja BGP, zaakceptowane trasy i na końcu polityka eksportu. Brak danych na wcześniejszym poziomie uniemożliwia pewne wnioskowanie o późniejszym.

| Fragment ze zdjęć                              | Ocena                                                                                              | Uzasadnienie                                                                                                         |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| AS12–AS13: `1.0.0.1/30` i `1.0.0.2/30`         | Matematycznie para hostów jednej podsieci `/30`; nie jest to adresacja prywatna ani dokumentacyjna | Obie końcówki są w `1.0.0.0/30`, ale to przykład nieprzeznaczony do kopiowania do sieci publicznej                   |
| AS15–AS16: `2.0.0.1/30` i `2.0.0.2/30`         | Matematycznie para hostów jednej podsieci `/30`; ten sam problem z zakresem                        | Wspólna podsieć nie dowodzi, że sesja BGP została skonfigurowana                                                     |
| Pozostałe linie przez SW                       | Brak danych do potwierdzenia sesji                                                                 | Nie podano pełnej adresacji, masek i reguł VLAN; switch L2 nie tworzy automatycznie sąsiedztw BGP                    |
| Gałąź `18.0.0.2/29` oraz brama `18.0.0.129/29` | Niespójna dla zwykłej bramy w tej samej podsieci                                                   | Pierwszy adres jest w `18.0.0.0/29`, drugi w `18.0.0.128/29`                                                         |
| Węzeł po prawej stronie rysunku                | ASN to AS18                                                                                        | Odczyt potwierdził użytkownik; fotografia nie oddaje czytelnie ręcznego zapisu. Numer ASN i prefiks 18.x są odrębne. |

Poprawne sprawdzenie `/30`: maska to `255.255.255.252`, bloki mają po cztery adresy; w `1.0.0.0/30` adresem sieci jest `.0`, hostami `.1–.2`, a broadcastem `.3`. Poprawne sprawdzenie `/29`: maska `255.255.255.248`, osiem adresów na blok. W `18.0.0.0/29` hosty to `.1–.6`, zaś `18.0.0.128/29` ma hosty `.129–.134`. Te rachunki opisują matematykę adresacji, nie uprawnienie do użycia lub publicznego ogłaszania danego prefiksu.

#### Uzupełnienie: IPv6, DNS i diagnostyka w praktyce

IPv6 nie oznacza wyłącznie adresów globalnie routowalnych: GUA zwykle mieszczą się w `2000::/3`, ULA w `fc00::/7`, a link-local w `fe80::/10`. Adres link-local działa na danym łączu i jest potrzebny m.in. do Neighbor Discovery; nie służy do routowania przez Internet. Anycast to ten sam adres przypisany wielu węzłom, a routing dostarcza pakiet do jednego z nich według bieżącej topologii.

DNS rozdziela nazwę od adresu: klient pyta resolver, który może odpowiedzieć z cache albo wykonać rekurencję. Port 53 może używać UDP (typowe zapytania) i TCP (m.in. duże odpowiedzi oraz transfery stref); DoT używa domyślnie TCP/853, DoQ UDP/853. W BIND `listen-on` ogranicza lokalne interfejsy nasłuchu, natomiast uprawnienie do rekurencji i zapytań kontrolują odrębne ustawienia — nasłuch na interfejsie nie jest równoznaczny z otwartym resolverem dla wszystkich.

Gdy adresacja wydaje się poprawna, diagnozuj od najbliższego elementu: link i VLAN → ARP/NDP i brama → tablica routingu obu stron → zapora/ACL/NAT → ścieżka powrotna → ICMP i aplikacja. Ping może być blokowany mimo działającej usługi, dlatego testuj także TCP do właściwego portu, rozwiązywanie DNS i trasę (`traceroute`/`tracepath`). Dla NAT sprawdź osobno regułę translacji i regułę zezwalającą na forwarding; są to różne funkcje.

- **1. Wymień wszystkie 7 warstw modelu ISO/OSI od dołu do góry wraz z jednostkami PDU:** L1 Fizyczna (bity) -\> L2 Łącza danych (ramka) -\> L3 Sieciowa (pakiet) -\> L4 Transportowa (segment TCP / datagram UDP) -\> L5 Sesji (dane) -\> L6 Prezentacji (dane) -\> L7 Aplikacji (dane).

- **2. Podaj wartości EtherType dla IPv4, ARP i IPv6 oraz TPID typowego tagu 802.1Q:** IPv4 = 0x0800; ARP = 0x0806; IPv6 = 0x86DD; TPID = 0x8100.

- **3. Jaki jest minimalny i maksymalny rozmiar ramki Ethernet zwykłej oraz tagowanej (bez preambuły i SFD)?** Zwykła: 64 B – 1518 B. Tagowana 802.1Q: 68 B – 1522 B. Standardowe MTU (pole danych) = 1500 B; Jumbo Frame MTU = 9000 B.

- **4. Ile maksymalnie sieci VLAN można utworzyć w standardzie IEEE 802.1Q i dlaczego?** 4094 użyteczne sieci VLAN (numery 1–4094), ponieważ pole VID ma 12 bitów (2^12 = 4096 kombinacji), ale wartości 0 i 4095 są zarezerwowane przez standard.

- **5. Jak rozpoznać po adresie MAC, czy jest to ramka Unicast, Multicast czy Broadcast?** Broadcast to zawsze FF:FF:FF:FF:FF:FF. Dla pozostałych patrzymy na drugą cyfrę szesnastkową pierwszego oktetu (bit I/G): cyfra parzysta (0,2,4,6,8,A,C,E) = Unicast; cyfra nieparzysta (1,3,5,7,9,B,D,F) = Multicast.

- **6. Ile adresów i ile użytecznych hostów ma sieć z maską /29?** h = 32 − 29 = 3 bity hosta -\> 2^3 = 8 wszystkich adresów, z czego 6 użytecznych dla hostów (odejmujemy adres sieci i broadcast).

- **7. Dlaczego hosty w różnych VLAN-ach nie komunikują się bezpośrednio i jak temu zaradzić?** Każdy VLAN to odrębna domena rozgłoszeniowa w warstwie 2. Aby umożliwić komunikację między nimi, należy dodać urządzenie warstwy 3 (router w konfiguracji Router-on-a-Stick na porcie Trunk lub przełącznik warstwy 3 z interfejsami SVI/IRB) oraz przypisać każdemu VLAN-owi osobną, nienakładającą się podsieć IP.

- **8. Jak działa przełącznik po włączeniu i kiedy zaczyna zachowywać się jak hub?** Realizuje 4 operacje: Learning (zapisuje źródłowy MAC do tablicy CAM/FDB), Flooding (rozsyła ramki z nieznanym docelowym MAC lub broadcast na wszystkie porty w VLAN-ie oprócz źródłowego), Forwarding (przesyła ramki ze znanym MAC tylko na port docelowy), Filtering (odrzuca ruch lokalny na tym samym porcie). Nieznany unicast może być zalany w obrębie VLAN-u; nawet przy przepełnionej tablicy przełącznik nie staje się dosłownie hubem i nadal respektuje granice VLAN-u.

- **9. Co powoduje pętlę w warstwie 2 i jakie protokoły jej zapobiegają?** Nadmiarowe połączenie między przełącznikami może spowodować burzę rozgłoszeniową i niestabilność tablic MAC, ponieważ ramka Ethernet nie ma pola TTL. Pętlom zapobiegają protokoły drzewa rozpinającego, takie jak STP, RSTP i MSTP. Czas konwergencji zależy od topologii, konfiguracji oraz implementacji.

- **10. Czym różni się MACsec od IPsec?** MACsec (IEEE 802.1AE) chroni komunikację Ethernet na łączu hop-by-hop i — zależnie od konfiguracji — zapewnia poufność oraz integralność ramek. IPsec zabezpiecza pakiety IP na warstwie 3, np. między hostami lub bramami VPN.

## Pytania powracające, przewidywanie kolejnych zajęć i temat dodatkowy <a id="sec-15"></a>

Poniższy zestaw powstał z porównania transkrypcji wykładów 1–5, wariantów z laptopa i telefonu oraz aktualnego podręcznika. Wiele plików `.srt` i `.txt` jest różnymi eksportami tych samych nagrań albo powtórzonymi rozpoznaniami; dlatego powtórzenia liczę **tematycznie**, a nie jako surowe wystąpienia słów. Rozpoznawanie mowy myli nazwy protokołów i liczby, więc odpowiedzi podają sens zagadnienia, a nie niepewny cytat.

### Pytania, do których prowadzący regularnie wraca

Pytania są uporządkowane według tego, jak często wracały jako sprawdzenie wcześniejszego materiału lub były podstawą dalszego wywodu. To jakościowa ocena po połączeniu duplikatów, nie statystyka automatycznego rozpoznawania.

| Pytanie                                                                            | Odpowiedź do powiedzenia własnymi słowami                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Czym różni się hub od switcha?**                                                 | Hub działa w warstwie fizycznej i powiela sygnał na pozostałe porty. Switch uczy się źródłowych adresów MAC w FDB i przekazuje znany unicast do właściwego portu; nieznany unicast i broadcast zalewa w obrębie danego VLAN-u. Switch nie staje się przez to dosłownie hubem. [Rozdz. 5.1](#sec-5-1)                                                                                                      |
| **Czy dwa hosty mogą się komunikować bez routera?**                                | Jeśli mają zgodny prefiks i są w tej samej domenie L2, host rozwiązuje adres drugiego urządzenia do MAC przez ARP (IPv4) lub NDP (IPv6) i wysyła ramkę bezpośrednio. Gdy cel jest poza lokalną podsiecią, wysyła pakiet do bramy; potrzebne są trasy także w kierunku powrotnym. [ARP/NDP](#sec-4-4), [routing](#sec-8-2)                                |
| **Co daje VLAN i jak połączyć dwa VLAN-y?**                                        | VLAN tworzy osobną domenę rozgłoszeniową L2. Port access przypisuje zwykle urządzenie końcowe do jednego VLAN-u, a trunk może przenosić wiele VLAN-ów. Komunikację między VLAN-ami wykonuje router lub przełącznik L3; w typowym projekcie każdemu VLAN-owi przypisuje się własną, niepokrywającą się podsieć. [Rozdz. 5.4](#sec-5-4), [inter-VLAN](#sec-8-1) |
| **Jak obliczyć sieć z adresu i maski?**                                            | Dla `10.10.10.77/27` maska to `255.255.255.224`; operacja IP AND maska daje `10.10.10.64`. Blok ma 32 adresy: sieć `.64`, hosty `.65–.94`, broadcast `.95`. [CIDR i metoda obliczeń](#sec-6-3), [Diagram 6.3-A](#fig-diagram-6-3-a-podzia-puli-24-na-coraz-mniejsze-prefiksy-cidr)                                                                                                                         |
| **Czym CIDR różni się od adresowania klasowego?**                                  | Klasy A/B/C miały historyczne granice `/8`, `/16`, `/24`. CIDR pozwala wybrać dowolną długość prefiksu, np. `/27`, dopasować rozmiar do potrzeb i agregować tylko właściwie wyrównane bloki. Współczesny routing działa na prefiksach, nie na sztywnych klasach. [Rozdz. 6.3](#sec-6-3)                                                                                                                    |
| **Ile adresów mieści IPv6 `/64`?**                                                 | Matematycznie `2⁶⁴` kombinacji adresu interfejsu. To nie znaczy, że każdy dostawca przydziela dokładnie `/64` klientowi: delegowany prefiks może obejmować kilka podsieci `/64`. Na przykład z `/56` można utworzyć 256 podsieci `/64`. Hosty nie muszą używać identyfikatora wyprowadzanego z MAC. [IPv6](#sec-6-5)                                                                                                        |
| **Jak opisać trasę statyczną?**                                                    | Podaj sieć docelową wraz z prefiksem oraz next hop albo interfejs wyjściowy. Upewnij się, że next hop jest osiągalny i że router po drugiej stronie ma trasę zwrotną. Sama trasa w jednym kierunku nie gwarantuje dwukierunkowej komunikacji. [Rozdz. 8.2](#sec-8-2)                                                                                                                                  |
| **Czym różnią się metryka, AD i LPM?**                                             | Metryka porównuje trasy wewnątrz danego protokołu, AD (jeśli platforma go używa) wybiera preferowane źródło trasy do tego samego prefiksu, a LPM wybiera w FIB najdłuższy pasujący prefiks dla adresu konkretnego pakietu. To różne etapy. [Diagram 8.2-A](#fig-diagram-8-2-a-od-kandydat-w-routingu-do-przekazania-pakietu), [Diagram 8.2-B](#fig-diagram-8-2-b-lpm-wybiera-najbardziej-szczeg-ow-pasuj-c-tras)                                                 |
| **Czy RT1 ma bezpośrednią przyległość OSPF z RT5, jeśli trasa biegnie przez RT3?** | Nie przez zwykły routing L3: RT1 może otrzymać trasę przez RT3, ale nie staje się bezpośrednim sąsiadem RT5. Wspólna usługa L2, np. odpowiednio skonfigurowany VPLS, może umożliwić bezpośrednią wymianę Hello, jeśli zgadza się też adresacja, area, timery, uwierzytelnianie i MTU. [Rozdz. 8.3.4](#sec-8-3-4)                                                                                                                    |
| **Dlaczego poprawny adres IP nie wystarcza, żeby działał ping albo usługa?**       | Sprawdź kolejno: link i VLAN, adres/maskę, ARP/NDP, bramę, trasę w obu kierunkach, ACL/firewall/NAT, a potem ICMP i właściwy port aplikacji. Ping może być blokowany mimo działającej usługi; udany ping nie potwierdza, że DNS ani serwer aplikacyjny odpowiada. [Diagnostyka warstwowa](#sec-12-1), [pytanie z wykładu](#sec-12-2)                        |
| **Kiedy użyć TCP, a kiedy UDP?**                                                   | TCP daje uporządkowany strumień bajtów, potwierdzenia i retransmisje. UDP przenosi niezależne datagramy bez zapewniania dostarczenia i kolejności przez sam protokół; aplikacja może potrzebować własnych mechanizmów niezawodności. Sprawdź też port i wymagania konkretnej usługi. [Rozdz. 9.1](#sec-9-1)                                                                                                                           |
| **Co jest potrzebne, aby BGP zestawił sesję?**                                     | Routery muszą mieć osiągalne endpointy IP; konfiguruje się adres sąsiada i oczekiwany ASN drugiej strony, a następnie uzgadnia sesję przez TCP/179. Po stanie `Established` trzeba jeszcze zweryfikować politykę, otrzymane i zaakceptowane trasy oraz eksport. [BGP w praktyce](#sec-8-3-7-1)                                                                                                                   |
| **Czym różnią się eBGP i iBGP?**                                                   | eBGP wymienia trasy między różnymi AS, iBGP między routerami tego samego AS. Historyczny protokół o nazwie EGP jest czym innym niż eBGP. [Rozdz. 8.3.5](#sec-8-3-5)                                                                                                                                                                                                                                                            |
| **Co robią LOCAL_PREF, AS_PATH i MED?**                                            | LOCAL_PREF ustala preferowane wyjście wewnątrz własnego AS (zwykle wyższa wartość wygrywa); AS_PATH opisuje przejście przez ASN i pomaga wykrywać pętle; MED może sugerować sąsiedniemu AS punkt wejścia (zwykle niższy jest preferowany). Polityka i implementacja wpływają na porównanie. [Atrybuty BGP](#sec-8-3-6)                                                                                                             |
| **Czy podłączenie do IXP zapewnia dostęp do całego Internetu?**                    | Nie. IXP daje wspólną infrastrukturę do peeringu; zasięg zależy od sieci, z którymi zestawiono sesje i uzgodniono wymianę tras. Tranzyt IP od dostawcy zapewnia osiągalność dalej zgodnie z umową. [Tranzyt, peering i IXP](#tranzyt-peering-ixp-i-koszty-połączenia)                                                                                                                                                                                            |
| **Co trzeba sprawdzić przed restartem przełącznika lub routera?**                  | Zakres urządzenia, uplinki i zależne usługi, ścieżki zapasowe, kopię konfiguracji, uzgodnione okno, plan testów i sposób cofnięcia. Po restarcie weryfikuje się porty, VLAN-y, routing i usługi — nie tylko to, czy urządzenie odpowiada. [Operacje NOC](#sec-11-4)                                                                                                                                                                                              |

### Co wynika z kontekstu kolejnych wykładów

Poniższe wnioski są syntezą układu tematów, przykładów i pytań kontrolnych z transkrypcji 1–5, a nie dosłowną deklaracją prowadzącego o egzaminie.

- **Pojęcia są sprawdzane przez porównanie.** W kolejnych zajęciach wracają pary takie jak hub/switch, access/trunk, routing statyczny/dynamiczny, metryka/AD oraz eBGP/iBGP i EGP. Przygotowując odpowiedź, warto podać nie tylko definicję, lecz także warstwę działania i skutek dla pakietu lub ramki.
- **Teoria ma prowadzić do diagnozy.** Pytanie o poprawny adres IP i niedziałający ping pokazuje, że trzeba rozumować przez kolejne zależności: link → VLAN → adresacja i sąsiad → trasa w obie strony → filtr/usługa. Pojedynczy test nie potwierdza działania całej ścieżki.
- **Topologie z tablicy są zadaniami z warunkami.** Przykłady RT1–RT3–RT5 i BGP nie sprowadzają się do odczytania strzałek. Trzeba ustalić, czy routery mają wspólny segment L2, zgodne parametry protokołu, adresację i politykę tras.
- **W wykładzie 5 konfiguracja przechodzi w usługę operatorską.** Pytania o full feed, wielu sąsiadów, IXP i koszty sugerują rozumienie wymagań klienta i konsekwencji wyboru. Stąd prognoza niżej kładzie nacisk na konfigurację peer-a oraz sprawdzenie tras po zestawieniu sesji.

**Wniosek do odpowiedzi ustnej:** nazwij mechanizm, podaj warunek, wyjaśnij skutek i wskaż test, który potwierdza działanie. Ta forma odpowiada zarówno pytaniom definicyjnym, jak i scenariuszom z transkrypcji.

### Co może paść na początku kolejnego wykładu

To prognoza na podstawie ostatniego dostępnego nagrania z BGP oraz powtarzającego się zwyczaju sprawdzania poprzednich zajęć. Nie jest zapowiedzią prowadzącego ani pewną listą egzaminacyjną. W transkrypcji komputerowej wypowiedź o egzaminie rozpoznano jako „zestawienie sesji WGP”; kontekst wykładu i pozostałe rozpoznania wskazują, że chodzi o **sesję BGP**, lecz sam skrót w tym jednym miejscu jest błędem ASR.

| Prawdopodobne pytanie na wejściu                                            | Krótka odpowiedź                                                                                                                                                                                 |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Jakie informacje wpiszesz, by skonfigurować sąsiada eBGP?**               | Lokalny ASN, adres IP sąsiada, oczekiwany zdalny ASN, stabilny router ID i reguły importu/eksportu; wcześniej zapewnij łączność IP i dostęp do TCP/179. Konkretna składnia zależy od producenta. |
| **Co oznaczają LOCAL i REMOTE w ramce konfiguracji?**                       | LOCAL to adres i ASN routera, na którym pracujesz; REMOTE to adres i ASN peer-a. Na drugim routerze perspektywa LOCAL/REMOTE odwraca się. Router ID nie jest adresem peer-a.                     |
| **Czy stan `Established` oznacza, że sieć ma łączność z każdym prefiksem?** | Nie. Oznacza, że sesja protokołu działa. Trasy mogą być odrzucone przez filtry, niewybrane, niezainstalowane w FIB albo nieogłoszone drugiej stronie.                                            |
| **Jakie trasy przyjmiesz od operatora: pełną tablicę czy default?**         | Zależy od potrzeb polityki, liczby łączy, pamięci i mocy routera. Trasa domyślna jest prostsza, full feed daje więcej wyboru ścieżek, a zestaw ograniczony obejmuje tylko uzgodnione prefiksy.   |
| **Co musi chronić polityka importu i eksportu?**                            | Import powinien dopuścić tylko uzgodnione, poprawne trasy; eksport tylko własne lub umownie dozwolone. Kontroluj prefiksy, długości, ASN/AS_PATH, limity i wyniki RPKI.                          |

### Temat dodatkowy: od wymagań klienta do bezpiecznej sesji BGP

Transkrypcja ostatniego wykładu przechodzi od konfiguracji sąsiada do perspektywy operatora: przed doborem połączenia trzeba dowiedzieć się, czego klient oczekuje. To ważne, bo technicznie działający BGP może nadal realizować złą usługę, jeśli klient potrzebował redundancji, kontroli tras albo IPv6, a otrzymał tylko prostą trasę domyślną.

| Pytanie projektowe                        | Co trzeba ustalić                                                             | Jak wpływa na rozwiązanie                                                             |
| ----------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Jakie miejsca i sieci mają być osiągalne? | Lokalizacje, IPv4/IPv6, prefiksy własne i odbierane                           | Zakres tras, liczba peerów i potrzeba osobnych sesji                                  |
| Jak klient chce wybierać wyjście?         | Jedno łącze czy multihoming, preferowany operator, ruch krytyczny             | Default, ograniczony zestaw lub full feed; ewentualnie LOCAL_PREF i polityka          |
| Jaką osiągalność kupuje?                  | Tranzyt globalny, peering do wybranych sieci czy oba                          | Sam port IXP nie jest globalnym tranzytem; relacje muszą być zawarte i skonfigurowane |
| Co klient może ogłaszać?                  | ASN, przydział prefiksów, uprawnienie do ich ogłoszenia i maksymalne długości | Jawne filtry eksportu, weryfikacja originu, limity i dokumentacja uzgodnień           |
| Jak ma wyglądać odporność?                | Niezależni dostawcy, fizycznie różne trasy, zachowanie po awarii              | Testy failover, routing zwrotny, monitoring i plan utrzymania                         |
| Jakie są ograniczenia operacyjne?         | Sprzęt, pamięć, przepustowość, obsługa i budżet                               | Możliwość obsługi full feed oraz całkowity koszt usługi, nie tylko cena portu         |

**Diagram 15-A — Od wymagań klienta do sprawdzenia przepływu tras BGP.** <a id="fig-diagram-15-a-od-wymaga-klienta-do-sprawdzenia-przep-ywu-tras-bgp"></a>

```mermaid
flowchart LR
  REQ["1 · wymagania i umowa"] --> ADDR["2 · ASN, prefiksy i adresy peerów"]
  ADDR --> REACH["3 · VLAN/L3 i osiągalność IP"]
  REACH --> TCP["4 · TCP/179 i BGP OPEN"]
  TCP --> EST["5 · sesja Established"]
  EST --> IN["6 · IMPORT: otrzymane → zaakceptowane"]
  IN --> RIB["7 · wybór trasy i instalacja w RIB/FIB"]
  RIB --> OUT["8 · EXPORT: dozwolone UPDATE"]
  OUT --> TEST["9 · test trasy i drogi powrotnej"]
```

Ten przebieg wyjaśnia, dlaczego samo skonfigurowanie polecenia `neighbor` nie zamyka zadania. Każdy etap ma osobny test:

1. **Wymagania:** jakie prefiksy mają być osiągalne i jakie relacje tranzytowe/peeringowe dopuszcza umowa?
2. **Tożsamość i adresacja:** czy ASN po obu stronach są zgodne z planem, a adresy peerów osiągalne w jednej podsieci lub przez poprawnie skonfigurowane eBGP multihop?
3. **Transport i sesja:** czy TCP/179 działa, nie blokuje go ACL, a router otrzymuje oczekiwany ASN w komunikacie OPEN?
4. **Import:** ile tras otrzymano, ile zaakceptowano i dlaczego ewentualne pozostałe odrzucono?
5. **Wybór:** która trasa została najlepsza i czy pojawiła się w RIB/FIB? Sama trasa w bazie BGP nie zawsze oznacza instalację do przekazywania pakietów.
6. **Eksport i test end-to-end:** czy właściwe prefiksy zostały wysłane do właściwego peer-a, a ruch ma także drogę powrotną?

#### Najważniejsze informacje i krótkie streszczenie BGP

- **BGP wymienia osiągalność prefiksów między routerami; nie wykrywa automatycznie, które trasy wolno ogłaszać.** To musi określać polityka.
- **eBGP** łączy różne AS, **iBGP** rozpowszechnia trasy wewnątrz jednego AS; standardowa sesja korzysta z TCP/179.
- Działająca sesja (`Established`) nie oznacza jeszcze działającej ścieżki do celu. Sprawdź oddzielnie trasy odebrane, zaakceptowane, najlepsze, zainstalowane i ogłoszone.
- `LOCAL_PREF` pomaga wybrać wyjście w obrębie AS, `AS_PATH` pomaga wykrywać pętle i wpływa na wybór zewnętrzny, a `MED` może sugerować punkt wejścia. Żaden atrybut nie gwarantuje samodzielnie wyniku polityki drugiego AS.
- **Tranzyt** zapewnia dalszą osiągalność według umowy; **peering** wymienia uzgodnione trasy; **IXP** daje miejsce/infrastrukturę do peeringu, ale sam nie jest dostawcą pełnej łączności Internetowej.
- Filtry importu/eksportu, limity prefiksów, walidacja RPKI i monitoring ograniczają ryzyko błędnego ogłoszenia. ASPA ma dotyczyć autoryzacji relacji dostawców, a nie potwierdzać całej trasy.

**Model odpowiedzi na pytanie o uruchomienie eBGP:** „Najpierw potwierdzę wymagania, uprawnione prefiksy i relację z operatorem. Zapewnię adresację i osiągalność peerów, skonfiguruję lokalny i zdalny ASN oraz TCP/179, a po `Established` zweryfikuję filtry importu/eksportu, zaakceptowane trasy w RIB/FIB, ogłoszenia do sąsiada i drogę powrotną.”

### Ostatnie powtórzenie całego łańcucha komunikacji

**Diagram 15-B — Pięć kolejnych warstw sprawdzanych przy komunikacji aplikacji.** Najpierw potwierdź link, następnie przejście przez warstwę 2 i 3, transport oraz usługę aplikacyjną.

```mermaid
flowchart LR
  L1["L1 · medium i link"] --> L2["L2 · MAC, switch i VLAN"]
  L2 --> L3["L3 · IP, maska i routing"]
  L3 --> L4["L4 · TCP/UDP i port"]
  L4 --> L7["L7 · DNS, HTTP i usługa"]
```

<a id="fig-diagram-15-b-pi-c-kolejnych-warstw-sprawdzanych-przy-komunikacji-aplikacji"></a> Gdy usługa nie działa, nie przeskakuj od razu do aplikacji: weryfikuj od warstwy fizycznej w górę, a potem sprawdź drogę powrotną. To streszcza wspólną logikę pytań z wykładów o linku, VLAN, adresacji, trasach, DNS i portach.

## Korekty materiałów wejściowych <a id="sec-16"></a>

Najważniejsze wykryte rozbieżności opisano w osobnym pliku `Technologie_sieciowe_B1-16_KOREKTY.md`. Warto zapamiętać:

- IPv6 ma EtherType `0x86DD`; `0x08DD` z notatek jest błędem. TPID używany w typowym tagu 802.1Q to `0x8100`.
- W tablicy warstwy 2 przełącznika właściwym pojęciem jest FDB/tablica MAC (CAM w opisie pamięci); FIB zwykle oznacza tablicę przekazywania IP.
- Wartości AD 20/90/110/115/120/170/200 w tabeli routingu to przykładowe domyślne wartości Cisco, nie parametry standardów routingu. Nie znaleziono podstaw do podawanej miejscami wartości IS-IS 116.
- Napełnienie tablicy MAC nie powoduje kolizji w pełnym dupleksie i nie zamienia przełącznika w hub; powoduje przede wszystkim flooding nieznanego unicastu w obrębie VLAN-u.
- IPv6 nie oznacza „wyłącznie publicznych adresów” ani automatycznego używania MAC jako identyfikatora. Istnieją m.in. adresy link-local i ULA, a hosty mogą używać prywatnościowych identyfikatorów interfejsu. NAT64/DNS64 umożliwia określony rodzaj komunikacji IPv6→IPv4.
- DoT domyślnie używa TCP/853; DNS over QUIC (DoQ) używa UDP/853.
- W zapisie tablicy z 27.11 H1/H4 mają adresy `192.168.100.10/24` i `192.168.100.11/24`. Poprzedni DOCX podawał `/26`; trasy `/32` na routerach nie zmieniają jednak decyzji tych hostów o ARP dla adresu z ich własnego `/24`.
- Wzmianka z wykładu o trasie do `192.168.100.11/32` i NAT na tablicy wymaga rozdzielenia: trasa `/32` jest statyczną trasą hostową; `MASQUERADE` w Linuksie należy do tabeli `nat`, łańcucha `POSTROUTING`, a nie do zwykłego `FORWARD` w tabeli `filter`.

## Źródła i literatura <a id="sec-17"></a>

Rozdział gromadzi dokumenty normatywne, rejestry i dokumentację techniczną przywołane w podręczniku. RFC opisują standard lub praktykę protokołu; dokumentacja producenta opisuje konkretną implementację. Linki sprawdzono przy opracowaniu materiału, a dokumenty robocze IETF mogą się zmieniać.

### Dokumenty IETF i RFC

| Temat                            | Źródło                                                                                                                                                                    | Zakres wykorzystania                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| IPv4, podsieci i sieci prywatne  | [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918.html)                                                                                                                   | Prywatne zakresy adresów IPv4                                            |
| NAT                              | [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022.html)                                                                                                                   | Translacja adresów IPv4                                                  |
| DNS                              | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html), [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html), [RFC 7766](https://www.rfc-editor.org/rfc/rfc7766.html) | Architektura, komunikaty oraz wymóg obsługi TCP                          |
| DNS i ryzyko otwartej rekurencji | [RFC 5358](https://www.rfc-editor.org/rfc/rfc5358.html)                                                                                                                   | Ograniczanie nadużyć resolverów rekurencyjnych                           |
| Historyczny protokół EGP         | [RFC 904](https://www.rfc-editor.org/rfc/rfc904.html)                                                                                                                     | Odróżnienie EGP od współczesnego eBGP                                    |
| OSPFv2                           | [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328.html)                                                                                                                   | Stany łącza, obszary, LSA i obliczanie tras                              |
| BGP-4                            | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271.html)                                                                                                                   | Sesje, komunikaty i wymiana tras BGP                                     |
| BGP Identifier                   | [RFC 6286](https://www.rfc-editor.org/rfc/rfc6286.html)                                                                                                                   | Identyfikator BGP i jego unikalność w AS                                 |
| Polityka eBGP                    | [RFC 8212](https://www.rfc-editor.org/rfc/rfc8212.html)                                                                                                                   | Domyślne zachowanie bez jawnych filtrów importu/eksportu                 |
| BGP route leak                   | [RFC 7908](https://www.rfc-editor.org/rfc/rfc7908.html)                                                                                                                   | Definicja i klasyfikacja wycieków tras                                   |
| Role BGP i OTC                   | [RFC 9234](https://www.rfc-editor.org/rfc/rfc9234.html)                                                                                                                   | Mechanizmy ograniczania i wykrywania części wycieków tras                |
| RPKI Origin Validation           | [RFC 6811](https://www.rfc-editor.org/rfc/rfc6811.html), [RFC 8481](https://www.rfc-editor.org/rfc/rfc8481.html), [RFC 8893](https://www.rfc-editor.org/rfc/rfc8893.html) | Walidacja originu prefiksu i aktualizacje reguł                          |
| ASPA                             | [Profil ASPA w IETF Datatracker](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/)                                                                       | Status dokumentu roboczego i model autoryzacji dostawców; status zmienny |
| DHCP                             | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131.html)                                                                                                                   | Dzierżawa konfiguracji IPv4                                              |
| IPv6 i SLAAC                     | [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200.html), [RFC 4862](https://www.rfc-editor.org/rfc/rfc4862.html)                                                          | IPv6 i autokonfiguracja bezstanowa                                       |
| ICMP i Neighbor Discovery        | [RFC 792](https://www.rfc-editor.org/rfc/rfc792.html), [RFC 4861](https://www.rfc-editor.org/rfc/rfc4861.html)                                                            | Diagnostyka IPv4 oraz rozpoznawanie sąsiadów IPv6                        |
| IGMP                             | [RFC 3376](https://www.rfc-editor.org/rfc/rfc3376.html)                                                                                                                   | Zarządzanie członkostwem grup multicast IPv4                             |
| Porty usług                      | [RFC 6335](https://www.rfc-editor.org/rfc/rfc6335.html)                                                                                                                   | Rejestracja i zakresy numerów portów                                     |
| UDP i TCP                        | [RFC 768](https://www.rfc-editor.org/rfc/rfc768.html), [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html)                                                            | Specyfikacje transportu datagramowego i strumieniowego                   |
| IPv6 DNS transport               | [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858.html), [RFC 9250](https://www.rfc-editor.org/rfc/rfc9250.html)                                                          | DNS over TLS i DNS over QUIC                                             |
| VXLAN                            | [RFC 7348](https://www.rfc-editor.org/rfc/rfc7348.html)                                                                                                                   | Enkapsulacja sieci nakładkowej VXLAN                                     |

### Rejestry i standardy organizacji

- [IANA — rejestr numerów AS](https://www.iana.org/assignments/as-numbers/as-numbers.xhtml): zakresy i alokacja ASN.
- [IEEE Registration Authority — adresy MAC](https://standards.ieee.org/products-programs/regauth/mac/): przydziały identyfikatorów organizacyjnych OUI i powiązanych bloków.
- IEEE 802.1Q: tagowanie VLAN i mostkowanie; IEEE 802.1ad: provider bridging/QinQ; IEEE 802.1AE: MACsec. Strona [IEEE Standards Association](https://standards.ieee.org/) jest punktem dostępu do dokumentów tych standardów.

### Dokumentacja implementacji

- [BIND 9 Reference](https://bind9.readthedocs.io/en/stable/reference.html): opcje serwera DNS, w tym nasłuch, zapytania i rekurencja.
- [Cisco Catalyst 1200/1300 Administration Guide](https://www.cisco.com/c/en/us/td/docs/switches/campus-lan-switches-access/Catalyst-1200-and-1300-Switches/Administration-Guide/catalyst-1200-admin-guide/get-to-know-your-switch.html): przykład funkcji przełączników konkretnej rodziny.
- [Cisco Catalyst QinQ Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/layer2-tunnels/layer2-tunnels-configuration-guide/c-configure-qinq.html): implementacyjny opis tunelowania VLAN.

### Materiały kursowe i źródłowe

Podstawą opracowania są materiały projektu: sylabus przedmiotu, notatki użytkownika w Xournal++ i odpowiadające im PDF, zdjęcia tablic, transkrypcje wykładów w `srt` oraz `ADD3/srt2`, a także dodatkowe dokumenty z katalogów `ADD`, `ADD2` i `ADD3`. Ich inwentaryzację i powiązanie z rozdziałami opisują [mapa projektu](analiza/mapa_projektu.md), [mapa tematyczna](analiza/mapa_tematyczna.md), [audyt transkrypcji](analiza/audyt_transkrypcji.md) i [kontrola kompletności](analiza/kontrola_kompletnosci.md).

Odręczne oznaczenie prawego węzła na zdjęciu zostało skorygowane zgodnie z doprecyzowaniem użytkownika: jest to **AS18**. Fotografia nie pozwalała na wiarygodne rozpoznanie znaku; wcześniejszy odczyt AS10 był błędny. Numer ASN i prefiks IPv4 pozostają odrębnymi polami, nawet gdy zapis liczbowy się pokrywa.
