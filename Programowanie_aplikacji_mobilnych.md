> Wersja do udostępnienia: grafiki SVG zostały osadzone bezpośrednio w tym pliku. Dokument nie potrzebuje katalogu z obrazami.

# Programowanie aplikacji mobilnych — podręcznik końcowy Android Studio

**Dla kogo:** dla studentki i studenta, którzy zaczynają tworzyć aplikacje Android w Android Studio i przygotowują się do laboratoriów oraz zaliczenia.

**Zakres:** Java, XML, widoki, układy, zdarzenia, Activity i jej cykl życia, Intent, zasoby, listy i adaptery, SharedPreferences, SQLite, gesty oraz zagadnienia omówione w sylabusie. Przykłady pochodzą z materiałów kursu lub są oznaczone jako dydaktyczne.

**Data opracowania:** 15 grudnia 2026 r.

## Spis treści

1. [Jak korzystać z podręcznika i zakres kursu](#1-jak-korzystać-z-podręcznika-i-zakres-kursu)
2. [Android Studio: projekt, uruchamianie, narzędzia](#2-android-studio-projekt-uruchamianie-narzędzia)
3. [Podstawy Javy używane w aplikacjach](#3-podstawy-javy-używane-w-aplikacjach)
4. [Projekt Android, Manifest i zasoby](#4-projekt-android-manifest-i-zasoby)
5. [XML, widoki i układy](#5-xml-widoki-i-układy)
6. [Activity i cykl życia](#6-activity-i-cykl-życia)
7. [Zdarzenia, formularze i walidacja](#7-zdarzenia-formularze-i-walidacja)
8. [Intent i przechodzenie między ekranami](#8-intent-i-przechodzenie-między-ekranami)
9. [Listy, Spinner, Adapter i Activity Result](#9-listy-spinner-adapter-i-activity-result)
10. [Zasoby, View Binding, Fragment, WebView i gesty](#10-zasoby-view-binding-fragment-webview-i-gesty)
11. [Przechowywanie danych i pozostałe tematy kursu](#11-przechowywanie-danych-i-pozostałe-tematy-kursu)
12. [Analiza programów z materiałów](#12-analiza-programów-z-materiałów)
13. [Kompletny przykład: porównywarka słów](#13-kompletny-przykład-porównywarka-słów)
14. [Rozwiązanie kolokwium 1: porównanie wyrazów](#14-rozwiązanie-kolokwium-1-porównanie-wyrazów)
15. [Rozwiązanie kolokwium 1: działania na liczbach](#15-rozwiązanie-kolokwium-1-działania-na-liczbach)
16. [Debugowanie i plan testowania](#16-debugowanie-i-plan-testowania)
17. [Słownik i lista do samodzielnej kontroli](#17-słownik-i-lista-do-samodzielnej-kontroli)
18. [Źródła i informacje uzupełnione](#18-źródła-i-informacje-uzupełnione)

### Legenda

- **Wymagane w kursie** — temat potwierdzony sylabusem, prezentacją, kodem wykładowcy lub testem.
- **Przykład wykładowcy** — nazwa i ścieżka do kodu z repozytorium.
- **Przykład dydaktyczny** — nowy kod do nauki, nieprzypisywany prowadzącemu.
- **Uzupełnienie** — krótka informacja techniczna potrzebna do użycia materiału; nie jest dodatkowym wymaganiem przedmiotu.

---

## 1. Jak korzystać z podręcznika i zakres kursu

Aplikacja mobilna to program działający na urządzeniu, który wykorzystuje jego ekran, wejście użytkownika i usługi systemu. Na tym kursie ćwiczysz tworzenie ekranów Android, łączenie ich z kodem Java i reakcję aplikacji na działania użytkownika.

Karta przedmiotu dotyczy roku akademickiego 2024/25 i wymienia 30 godzin wykładu oraz 30 godzin laboratorium. Obejmuje architekturę Androida z punktu widzenia programisty, Android Studio, strukturę projektu, Java, widoki i XML, zdarzenia, zasoby, cykl życia, gesty, wiele Activity i Intent, SharedPreferences, SQLite, dostawców treści (np. GPS), animacje oraz współbieżność. Laboratoria wymieniają m.in. kalkulator, suwaki, pola wyboru, ImageView, ScrollView, menu, dialogi i ListView.

Według tej karty laboratorium zalicza się średnią z dwóch kolokwiów praktycznych. Ocena wykładu jest obliczana jako `1/3 × ocena laboratorium + 2/3 × wynik testu pisemnego`. Progi testu w karcie: ocena 3 od 51%, 3,5 od 61%, 4 od 71%, 4,5 od 81%, 5 od 91%. To dane z sylabusa 2024/25; bieżące zasady potwierdź w aktualnych komunikatach prowadzącego.

Ucz się po kolei: najpierw projekt i Java, potem XML, widoki i zdarzenia, następnie Activity, Intent, listy i dane. Każdy temat ćwicz, uruchamiając aplikację i sprawdzając także błędne dane. **Mapa przedmiotu** pokazuje zależności między tematami.

<figure class="embedded-svg" aria-label="Mapa przedmiotu">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig1-title fig1-desc"><title id="fig1-title">Mapa przedmiotu: od widoku do aplikacji</title><desc id="fig1-desc">Schemat koncepcyjny kolejności nauki i powiązań tematów.</desc><defs><marker id="fig1-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">Mapa przedmiotu: od widoku do aplikacji</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Schemat koncepcyjny kolejności nauki i powiązań tematów.</text><path d="M 250.0 255.0 L 300.0 255.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><path d="M 490.0 255.0 L 540.0 255.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><path d="M 730.0 255.0 L 780.0 255.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><path d="M 970.0 255.0 L 1020.0 255.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><path d="M 608.6 300.0 L 526.4 440.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><text x="567.5" y="362.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">testuj</text><path d="M 610.0 485.0 L 680.0 485.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><text x="645.0" y="477.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">poprawiaj</text><path d="M 1051.4 300.0 L 853.6 440.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig1-arrow)" /><text x="952.5" y="362.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">integruj</text><rect x="60" y="210" width="190" height="90" rx="14" fill="#f1f5f9" stroke="#475569" stroke-width="2" /><text x="155.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#0f172a">Projekt Android</text><text x="155.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#0f172a">Gradle • Manifest</text><rect x="300" y="210" width="190" height="90" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="395.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">Java + XML</text><text x="395.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">klasy • widoki</text><rect x="540" y="210" width="190" height="90" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="635.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">Zdarzenia</text><text x="635.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">listener • walidacja</text><rect x="780" y="210" width="190" height="90" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="875.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">Komponenty</text><text x="875.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">Activity • Intent</text><rect x="1020" y="210" width="190" height="90" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="1115.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">Dane i API</text><text x="1115.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">lista • zapis</text><rect x="390" y="440" width="220" height="90" rx="14" fill="#fee2e2" stroke="#dc2626" stroke-width="2" /><text x="500.0" y="474.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#7f1d1d">Debugowanie</text><text x="500.0" y="496.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#7f1d1d">Logcat • przypadki</text><rect x="680" y="440" width="220" height="90" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="790.0" y="474.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">Samodzielny projekt</text><text x="790.0" y="496.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">integracja</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">SCHEMAT KONCEPCYJNY</text></svg>
<figcaption>Mapa przedmiotu</figcaption>
</figure>

---

## 2. Android Studio: projekt, uruchamianie, narzędzia

### Utworzenie projektu Java z widokami XML

1. Na ekranie startowym Android Studio wybierz **New Project**. Gdy projekt jest otwarty, użyj **File > New > New Project**.
2. W kategorii telefonu wybierz szablon widoków, zwykle **Empty Views Activity**. Nie wybieraj szablonu Compose, bo ten kurs używa ekranów XML.
3. Wpisz nazwę projektu, pakiet, lokalizację, język **Java** i minimalny poziom API. Dla projektu ćwiczeniowego zachowaj wartości proponowane przez prowadzącego lub wymagane przez pracownię.
4. Zatwierdź **Finish** i poczekaj na synchronizację Gradle.
5. W panelu **Project** przełącz widok na **Android**. Rozwiń `app`, aby zobaczyć `manifests`, `java` i `res`.

Aktualne nazwy szablonów i położenie opcji mogą różnić się między wydaniami Android Studio. Oficjalna instrukcja tworzenia projektu podaje **New Project**, konfigurację nazwy/pakietu/języka/API, a potem **Finish**. Dla tego kursu wybierz Java i wariant Views/XML. [Android Developers: tworzenie projektu](https://developer.android.com/studio/projects/create-project) (sprawdzono 15.12.2026).

### Otworzenie i uruchomienie istniejącego projektu wykładowcy

1. W Android Studio wybierz **Open**.
2. Wskaż główny katalog pojedynczego projektu, czyli ten, który zawiera `settings.gradle` lub `settings.gradle.kts`.
3. Poczekaj na **Gradle Sync**. Nie otwieraj wyłącznie podkatalogu `app`.
4. Wybierz urządzenie w pasku narzędzi.
5. Wybierz konfigurację uruchomieniową `app` i kliknij zielony przycisk **Run**.
6. Po instalacji sprawdź zachowanie aplikacji na emulatorze.

### Emulator

Emulator to wirtualne urządzenie. Aby dodać AVD (Android Virtual Device): otwórz **Device Manager**, wybierz **Create Device**, wskaż profil sprzętu, kliknij **Next**, wybierz obraz systemu i zatwierdź **Finish**. Pobranie obrazu systemu wymaga połączenia z Internetem. Możesz uruchomić emulator z listy urządzeń. Podstawowe kroki potwierdza [oficjalna instrukcja Device Manager](https://developer.android.com/studio/run/managing-avds) (sprawdzono 15.12.2026).

### Build, Run i okna diagnostyczne

- **Build** kompiluje projekt. Błąd na tym etapie zwykle dotyczy Java, XML, SDK lub Gradle.
- **Run** buduje, instaluje i uruchamia aplikację na urządzeniu.
- **Build Output** pokazuje komunikaty kompilatora i Gradle. Otwórz **View > Tool Windows > Build**.
- **Logcat** pokazuje logi i błędy z uruchomionej aplikacji. Otwórz **View > Tool Windows > Logcat**, wybierz emulator i proces aplikacji.
- **Layout Editor** służy do oglądania i edycji UI XML. Użyj kart **Code**, **Split** lub **Design**.

Jeśli projekt nie synchronizuje Gradle, odczytaj pierwszy błąd w Build Output, sprawdź wymagane SDK i nie zmieniaj przypadkowo wersji pluginu. Projekty kursowe z różnych roczników mogą mieć różne ustawienia.

---

## 3. Podstawy Javy używane w aplikacjach

### Zmienne i typy

Zmienna przechowuje wartość. Jej typ określa rodzaj wartości:

```java
String nazwa = "Ala";
int licznik = 3;
double cena = 12.50;
boolean poprawne = true;
```

`String` jest tekstem, `int` liczbą całkowitą, `double` liczbą z częścią ułamkową, a `boolean` przyjmuje `true` lub `false`. Znak `=` przypisuje wartość. Średnik kończy instrukcję.

### Warunki

```java
if (licznik > 0) {
    System.out.println("Dodatni");
} else {
    System.out.println("Zero lub ujemny");
}
```

`if` sprawdza warunek. Gdy warunek jest prawdziwy, wykonuje pierwszy blok; w przeciwnym razie wykonuje `else`. Nawiasy klamrowe obejmują instrukcje bloku.

### Porównywanie tekstu i liczb

Teksty porównuj metodą `equals`, a nie operatorem `==`:

```java
if (tekstA.equals(tekstB)) {
    // zawartość obu napisów jest taka sama
}
```

`==` porównuje referencje obiektów, a nie zawartość `String`. Dla liczb używaj np. `a > 0`, `a == 0`. `equalsIgnoreCase` porównuje tekst bez rozróżnienia wielkich i małych liter.

### Pętle i tablice

```java
String[] opcje = {"Pierwsza", "Druga", "Trzecia"};
for (int i = 0; i < opcje.length; i++) {
    System.out.println(opcje[i]);
}
```

Tablica przechowuje uporządkowany zestaw wartości jednego typu. Indeksy zaczynają się od zera. Pętla `for` powtarza blok tak długo, jak warunek pozostaje prawdziwy. `i++` zwiększa `i` o jeden. `length` podaje liczbę elementów.

### Metoda, parametr i wynik

```java
private int dodaj(int a, int b) {
    return a + b;
}
```

`private` ogranicza metodę do klasy, w której ją zapisano. `int` przed nazwą oznacza typ wyniku. `a` i `b` są parametrami metody; `return` oddaje wynik i kończy jej wykonanie. Gdy metoda niczego nie zwraca, zapisujemy `void`.

### Klasa i obiekt

Klasa opisuje rodzaj obiektu. `MainActivity` jest klasą ekranu. Obiekt `Button` jest konkretnym widokiem utworzonym na podstawie XML. Dziedziczenie zapisuje się słowem `extends`, np. `MainActivity extends AppCompatActivity`. Dzięki temu Activity otrzymuje zachowanie klasy bazowej, m.in. metody cyklu życia i możliwość załadowania widoku.

**Przydatne znaki:** `.` wywołuje metodę lub pobiera pole obiektu; `()` zawiera argumenty wywołania; `@Override` oznacza nadpisanie metody z klasy bazowej; `//` rozpoczyna komentarz do końca linii; `/* ... */` obejmuje komentarz wieloliniowy.

---

## 4. Projekt Android, Manifest i zasoby

Typowy moduł aplikacji ma następujące elementy:

| Ścieżka | Zastosowanie |
|---|---|
| `app/src/main/java/...` | Klasy Java, np. Activity |
| `app/src/main/res/layout/` | Ekrany XML |
| `app/src/main/res/values/` | Teksty, kolory, motywy i style |
| `app/src/main/res/drawable/` | Obrazy i grafiki |
| `app/src/main/AndroidManifest.xml` | Deklaracje aplikacji i komponentów |
| `app/build.gradle` lub `.kts` | Konfiguracja modułu, SDK, pluginu i zależności |
| `settings.gradle` lub `.kts` | Nazwa projektu i wykaz modułów |

### Manifest

Manifest mówi systemowi, jakie komponenty zawiera aplikacja. Activity uruchamiana z ikony ma filtr `MAIN` i `LAUNCHER`. W Androidzie 12 i nowszym Activity posiadająca filtr Intent musi jawnie określać `android:exported`. Główna aktywność jest eksportowana dla uruchomienia z launchera; wewnętrzny ekran aplikacji zwykle ma `false`.

W przykładzie końcowym Manifest deklaruje `MainActivity` i `ResultActivity`. Szczegóły `applicationId`, `namespace`, `minSdk` i `targetSdk` zależą od utworzonego projektu; nie kopiuj ich z innej grupy bez sprawdzenia.

### Zasoby

Teksty, kolory, ikony i układy otrzymują identyfikatory zasobów. Po kompilacji Android generuje klasę `R`. Przykłady:

- `R.layout.activity_main` — layout `activity_main.xml`;
- `R.id.button_porownaj` — widok o takim ID w XML;
- `R.string.app_name` — tekst z `strings.xml`;
- `R.color.green_result` — kolor z `colors.xml`.

Nazwy plików zasobów pisz małymi literami, bez spacji. Zmiana nazwy lub ID wymaga aktualizacji odwołań w kodzie.

---

## 5. XML, widoki i układy

XML opisuje hierarchię elementów ekranu. `View` jest widokiem, np. Button. `ViewGroup` jest kontenerem, np. ConstraintLayout, który rozmieszcza widoki potomne.

### Najczęstsze widoki

- `TextView` — pokazuje tekst.
- `EditText` — przyjmuje tekst od użytkownika.
- `Button` — przycisk wyzwalający działanie.
- `ImageView` — wyświetla grafikę.
- `CheckBox` — wybór włączony/wyłączony.
- `SeekBar` — suwak wartości.
- `Spinner` — wybór pozycji z rozwijanej listy.
- `ListView` — lista wierszy dostarczanych przez adapter.
- `ScrollView` — przewija zawartość przekraczającą rozmiar ekranu.
- `WebView` — wyświetla treść internetową wewnątrz ekranu aplikacji.

### Wymiary i atrybuty

- `android:layout_width` i `android:layout_height` określają wymiary widoku.
- `match_parent` wypełnia dostępne miejsce rodzica.
- `wrap_content` dopasowuje wymiar do zawartości.
- W ConstraintLayout `0dp` oznacza dopasowanie do ograniczeń (constraints), a nie widok o zerowej szerokości.
- `android:padding` to odstęp wewnątrz widoku.
- `android:layout_margin` to odstęp na zewnątrz widoku.
- `android:textSize` przyjmuje zwykle `sp`.
- Geometrię układu podawaj w `dp`, tekst w `sp`.
- `android:id="@+id/nazwa"` tworzy ID dostępne w Java jako `R.id.nazwa`.
- `android:hint` pokazuje podpowiedź w pustym polu.
- `android:inputType` dobiera klawiaturę i typ wejścia.

ConstraintLayout rozmieszcza elementy za pomocą powiązań do rodzica lub innych elementów. Widok powinien mieć poziome i pionowe constraints. Gdy brakuje constraints, jego pozycja może być nieprzewidywalna. **Diagram Java/XML/Manifest** pokazuje powiązania między plikami.

<figure class="embedded-svg" aria-label="Diagram Java/XML/Manifest">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig2-title fig2-desc"><title id="fig2-title">Jak Java łączy się z XML i Manifestem</title><desc id="fig2-desc">Schemat połączeń potwierdzony w projekcie w07p01_intent 2026/27.</desc><defs><marker id="fig2-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">Jak Java łączy się z XML i Manifestem</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Schemat połączeń potwierdzony w projekcie w07p01_intent 2026/27.</text><path d="M 305.0 240.0 L 400.0 240.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig2-arrow)" /><text x="352.5" y="232.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">ID → R.id</text><path d="M 517.5 430.0 L 517.5 290.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig2-arrow)" /><text x="517.5" y="352.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">R.layout / R.id</text><path d="M 730.0 240.0 L 635.0 240.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig2-arrow)" /><text x="682.5" y="232.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">nazwa komponentu</text><rect x="70" y="190" width="235" height="100" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="187.5" y="229.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">activity_main.xml</text><text x="187.5" y="251.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">widoki + ID</text><rect x="400" y="190" width="235" height="100" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="517.5" y="229.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">MainActivity.java</text><text x="517.5" y="251.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">findViewById + listener</text><rect x="730" y="190" width="235" height="100" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="847.5" y="229.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">AndroidManifest.xml</text><text x="847.5" y="251.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">deklaruje Activity</text><rect x="400" y="430" width="235" height="100" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="517.5" y="469.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">R / resources</text><text x="517.5" y="491.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">layout • string • drawable</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">RZECZYWISTE POWIĄZANIA PLIKÓW</text></svg>
<figcaption>Diagram Java/XML/Manifest</figcaption>
</figure>

### Plik XML aplikacji przykładowej

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:id="@+id/tytul"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Porównywarka słów"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <EditText
        android:id="@+id/pole_a"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Pierwszy wyraz"
        android:inputType="text"
        app:layout_constraintTop_toBottomOf="@id/tytul"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <EditText
        android:id="@+id/pole_b"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Drugi wyraz"
        android:inputType="text"
        app:layout_constraintTop_toBottomOf="@id/pole_a"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <Button
        android:id="@+id/button_porownaj"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Porównaj"
        app:layout_constraintTop_toBottomOf="@id/pole_b"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <TextView
        android:id="@+id/wynik"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="Wynik pojawi się tutaj"
        android:textSize="18sp"
        app:layout_constraintTop_toBottomOf="@id/button_porownaj"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <Button
        android:id="@+id/button_szczegoly"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Pokaż szczegóły"
        android:enabled="false"
        app:layout_constraintTop_toBottomOf="@id/wynik"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/button_reset" />

    <Button
        android:id="@+id/button_reset"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Reset"
        app:layout_constraintTop_toTopOf="@id/button_szczegoly"
        app:layout_constraintStart_toEndOf="@id/button_szczegoly"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

Każdy widok ma własne ID. Kod Java wyszukuje je przez `findViewById`. Element `app:layout_constraintTop_toBottomOf` ustawia widok pod wskazanym elementem. `xmlns:android` i `xmlns:app` określają przestrzenie nazw atrybutów. `@id/...` odwołuje się do ID już utworzonego w tym layoucie. Dla ekranu poziomego lub niskiego warto przewinąć zawartość; układ testowy trzeba uruchomić w emulatorze i sprawdzić, czy przyciski pozostają dostępne.

Oficjalna dokumentacja potwierdza, że layout XML trafia do `res/layout`, a Activity ładuje go przez `setContentView(R.layout.nazwa)`. [Android Developers: layouts](https://developer.android.com/develop/ui/views/layout/declaring-layout) (sprawdzono 15.12.2026).

---

## 6. Activity i cykl życia

Activity jest komponentem reprezentującym ekran. System Android tworzy ją i wywołuje jej metody cyklu życia.

Typowy start: `onCreate` → `onStart` → `onResume`. `onResume` oznacza, że ekran jest na pierwszym planie i może przyjmować interakcje. Przy zasłonięciu Activity traci fokus (`onPause`); kiedy przestaje być widoczna, następuje `onStop`. Po powrocie może być wywołane `onRestart`, a potem `onStart` i `onResume`. Przy kończeniu instancji może wystąpić `onDestroy`, ale nie należy zakładać, że system zawsze wywoła tę metodę przed zakończeniem procesu.

<figure class="embedded-svg" aria-label="Cykl życia Activity">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig3-title fig3-desc"><title id="fig3-title">Cykl życia Activity</title><desc id="fig3-desc">Uproszczony schemat callbacków zgodny ze slajdem lifecycle i demonstracją w06p01-cykl_zycia.</desc><defs><marker id="fig3-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">Cykl życia Activity</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Uproszczony schemat callbacków zgodny ze slajdem lifecycle i demonstracją w06p01-cykl_zycia.</text><path d="M 270.0 209.0 L 370.0 209.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><path d="M 560.0 209.0 L 660.0 209.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><path d="M 850.0 209.0 L 950.0 209.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><text x="900.0" y="201.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">utrata pierwszego planu</text><path d="M 1045.0 248.0 L 1045.0 400.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><text x="1045.0" y="316.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">ekran znika</text><path d="M 950.0 439.0 L 850.0 439.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><text x="900.0" y="431.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">wraca</text><path d="M 705.8 400.0 L 514.2 248.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><path d="M 950.0 439.0 L 560.0 439.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig3-arrow)" /><text x="755.0" y="431.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">kończenie</text><rect x="80" y="170" width="190" height="78" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="175.0" y="198.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">onCreate</text><text x="175.0" y="220.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">utworzenie</text><rect x="370" y="170" width="190" height="78" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="465.0" y="198.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">onStart</text><text x="465.0" y="220.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">widoczna</text><rect x="660" y="170" width="190" height="78" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="755.0" y="198.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">onResume</text><text x="755.0" y="220.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">interaktywna</text><rect x="950" y="170" width="190" height="78" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="1045.0" y="198.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">onPause</text><text x="1045.0" y="220.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">traci fokus</text><rect x="950" y="400" width="190" height="78" rx="14" fill="#fee2e2" stroke="#dc2626" stroke-width="2" /><text x="1045.0" y="428.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#7f1d1d">onStop</text><text x="1045.0" y="450.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#7f1d1d">niewidoczna</text><rect x="660" y="400" width="190" height="78" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="755.0" y="428.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">onRestart</text><text x="755.0" y="450.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">powrót</text><rect x="370" y="400" width="190" height="78" rx="14" fill="#f1f5f9" stroke="#475569" stroke-width="2" /><text x="465.0" y="428.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#0f172a">onDestroy</text><text x="465.0" y="450.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#0f172a">instancja kończy się</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">SCHEMAT LIFECYCLE OPARTY NA MATERIAŁACH</text></svg>
<figcaption>Cykl życia Activity</figcaption>
</figure>

### Co oznaczają callbacki?

| Metoda | Co robi się zwykle w tej metodzie? |
|---|---|
| `onCreate(Bundle)` | Początkowa konfiguracja ekranu, `setContentView`, wiązanie widoków |
| `onStart()` | Przygotowanie Activity do pokazania; ekran staje się widoczny |
| `onResume()` | Przywrócenie działania potrzebnego, gdy ekran jest aktywny |
| `onPause()` | Krótka reakcja na utratę pierwszego planu; zwolnienie aktywności wymagającej fokusu |
| `onStop()` | Reakcja na całkowitą niewidoczność ekranu |
| `onRestart()` | Callback przed ponownym uruchomieniem zatrzymanej Activity |
| `onDestroy()` | Zakończenie instancji; nie traktuj jako jedynego miejsca zapisu trwałych danych |

### Przykład wykładowcy

Ścieżka: `Git/2026_27_aplikacje_mobilne_w_inf/w06p01-cykl_zycia/app/src/main/java/com/example/w06p01_cykl_zycia/MainActivity.java`.

```java
@Override
protected void onStart() {
    super.onStart();
    String s = textView_01.getText().toString();
    s += "\nonStart";
    textView_01.setText(s);
}
```

`@Override` każe kompilatorowi sprawdzić, czy metoda nadpisuje metodę bazowej Activity. `protected` określa dostępność, `void` oznacza brak wartości zwracanej. Android wywołuje `onStart` przy przejściu Activity do widocznego stanu. `super.onStart()` uruchamia zachowanie klasy nadrzędnej. `getText()` pobiera tekst z TextView, `toString()` zamienia go na String, `+=` dokleja nazwę callbacku, a `setText` odświeża widok. Ten program demonstruje kolejność metod; dopisywanie do UI w `onPause`, `onStop` i `onDestroy` nie jest wzorcem zapisywania trwałych danych.

Oficjalny opis lifecycle potwierdza typowe przejścia i przestrzega, aby nie używać `onPause` do długiego zapisu danych lub operacji sieciowych. [Android Developers: Activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle) (sprawdzono 15.12.2026).

---

## 7. Zdarzenia, formularze i walidacja

Interfejs działa zdarzeniowo. Użytkownik klika przycisk, a widok wywołuje listener zarejestrowany przez kod.

```java
buttonPorownaj.setOnClickListener(v -> porownaj());
```

`setOnClickListener` przyjmuje listener kliknięcia i niczego nie zwraca. `v` to kliknięty View. Lambda `v -> porownaj()` oznacza, że przy kliknięciu zostanie wywołana metoda `porownaj`. Listener wykonuje się później, nie podczas tworzenia Activity.

### Pobranie tekstu z EditText

```java
String a = poleA.getText().toString().trim();
```

- `poleA` to obiekt EditText związany z XML.
- `getText()` pobiera zawartość pola.
- `toString()` zamienia ją na String.
- `trim()` usuwa spacje z początku i końca.
- `String a =` zapisuje rezultat w zmiennej `a`.

### Walidacja przed przetworzeniem

```java
if (a.isEmpty() || b.isEmpty()) {
    Toast.makeText(this, "Wpisz oba wyrazy", Toast.LENGTH_SHORT).show();
    return;
}
```

`isEmpty()` sprawdza, czy napis ma długość zero. `||` oznacza „lub”. Jeśli którekolwiek pole jest puste, aplikacja pokazuje Toast i `return` kończy bieżącą metodę, aby nie porównywać niekompletnych danych. `Toast.makeText` tworzy krótką wiadomość; `show()` ją wyświetla. `this` jest Activity używaną jako Context.

Waliduj każde wejście przed konwersją. `Integer.parseInt` i `Double.parseDouble` mogą zgłosić `NumberFormatException` przy pustym lub niepoprawnym tekście. Użyj `try/catch` lub sprawdź dane i pokaż zrozumiały komunikat.

### Aktualizacja UI i kolor

`textView.setText(...)` ustawia treść. `textView.setTextColor(...)` zmienia kolor. W tej aplikacji kolor jest dodatkiem do czytelnego komunikatu, a nie jedyną informacją. W testach zielony oznacza pozytywny wynik, czerwony negatywny. W kalkulatorze wynik równy zero nie jest ani dodatni, ani ujemny, więc pozostawiamy neutralny kolor.

---

## 8. Intent i przechodzenie między ekranami

`Intent` opisuje żądanie uruchomienia komponentu lub wykonania akcji. **Jawny Intent** wskazuje klasę aplikacji, którą trzeba uruchomić. **Niejawny Intent** opisuje rodzaj akcji i ewentualne dane; system szuka aplikacji, która może ją wykonać.

### Jawny Intent i przekazanie extras

```java
Intent intent = new Intent(MainActivity.this, ResultActivity.class);
intent.putExtra("slowo_a", a);
intent.putExtra("slowo_b", b);
startActivity(intent);
```

1. `new Intent(context, ResultActivity.class)` tworzy jawny Intent: pierwszy argument to kontekst źródłowy, drugi to klasa ekranu docelowego.
2. `putExtra(key, value)` dokłada do Intent parę klucz–wartość. Klucz odbiorcy musi być taki sam.
3. `startActivity(intent)` prosi Androida o uruchomienie ekranu. Intent przygotowany bez `startActivity` niczego nie przełączy.

W ekranie odbiorczym:

```java
String a = getIntent().getStringExtra("slowo_a");
```

`getIntent()` zwraca Intent, który uruchomił Activity; `getStringExtra` pobiera tekst dla klucza. Wynik może być `null`, jeśli klucz nie został przekazany. Warto użyć wartości domyślnej lub sprawdzić null.

### Intent niejawny

Prezentacja intencji podaje przykład `ACTION_VIEW` z URI strony. System dobiera aplikację, np. przeglądarkę. Przed wywołaniem należy pamiętać, że urządzenie może nie mieć obsługi dla danego URI. W programach wykładowcy występują też przykłady obsługi adresu WWW i `geo:`. Nie są one częścią aplikacji demonstracyjnej poniżej.

### Powrót z Activity

Naciśnięcie systemowego Back kończy bieżący ekran. Metoda `finish()` robi to jawnie i wraca do poprzedniej Activity na stosie. Nie tworzy nowej kopii ekranu źródłowego.

<figure class="embedded-svg" aria-label="Przepływ Intent">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig4-title fig4-desc"><title id="fig4-title">Intent: przekazanie danych do ekranu 3</title><desc id="fig4-desc">Rzeczywisty przepływ z w07p01_intent 2026/27.</desc><defs><marker id="fig4-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">Intent: przekazanie danych do ekranu 3</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Rzeczywisty przepływ z w07p01_intent 2026/27.</text><path d="M 225.0 265.0 L 275.0 265.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig4-arrow)" /><path d="M 460.0 265.0 L 510.0 265.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig4-arrow)" /><text x="485.0" y="257.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">explicit</text><path d="M 705.0 265.0 L 755.0 265.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig4-arrow)" /><text x="730.0" y="257.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">startActivity</text><path d="M 945.0 265.0 L 1000.0 265.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig4-arrow)" /><text x="972.5" y="257.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">odczyt + prezentacja</text><rect x="45" y="215" width="180" height="100" rx="14" fill="#f1f5f9" stroke="#475569" stroke-width="2" /><text x="135.0" y="254.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#0f172a">Użytkownik</text><text x="135.0" y="276.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#0f172a">wpisuje tekst</text><rect x="275" y="215" width="185" height="100" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="367.5" y="254.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">MainActivity</text><text x="367.5" y="276.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">EditText + klik</text><rect x="510" y="215" width="195" height="100" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="607.5" y="254.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">Intent</text><text x="607.5" y="276.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">putExtra(dana,…)</text><rect x="755" y="215" width="190" height="100" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="850.0" y="254.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">MainActivity3</text><text x="850.0" y="276.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">getExtras()</text><rect x="1000" y="215" width="190" height="100" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="1095.0" y="254.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">TextView</text><text x="1095.0" y="276.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">setText</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">RZECZYWISTY PRZEPŁYW KODU</text></svg>
<figcaption>Przepływ Intent</figcaption>
</figure>

---

## 9. Listy, Spinner, Adapter i Activity Result

### Adapter w Spinner

Przykład wykładowcy `Git/2025-26_Prog_aplikacji_mobilnych_W/w04p03/app/src/main/java/com/example/w04p03/MainActivity.java`:

```java
String[] zawartosci = {"Opcja 1", "Opcja 2", "Opcja 3"};
ArrayAdapter<String> adapter = new ArrayAdapter<>(
        this, android.R.layout.simple_list_item_1, zawartosci);
adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
spinner2.setAdapter(adapter);
```

Tablica przechowuje opcje. `ArrayAdapter<String>` łączy teksty z prostym layoutem wiersza. Pierwszy argument to Context, drugi layout wiersza, trzeci dane. `setDropDownViewResource` wybiera wygląd rozwijanej listy; `setAdapter` podłącza adapter do Spinnera.

`setOnItemSelectedListener` odbiera wybór. `onItemSelected(parent, view, position, id)` ma dostęp do kontrolki, widoku wybranego wiersza, indeksu i ID elementu. `switch(position)` może wybrać odpowiednią reakcję. Pamiętaj, że indeks liczy się od zera. Spinner może zgłosić pozycję początkową przy konfiguracji.

### ListView

ListView pokazuje pionową listę elementów. Adapter łączy dane z widokami wierszy. `ArrayAdapter` jest wygodny dla prostych danych tekstowych. W materiale `lab08p01` po zatwierdzeniu formularza napis jest dodawany do `ArrayList<String>`, a potem kolekcja trafia do adaptera i ListView.

```java
ArrayAdapter<String> adapter = new ArrayAdapter<>(
        this, android.R.layout.simple_list_item_1, lista);
listaZadan.setAdapter(adapter);
```

`ArrayAdapter` otrzymuje Activity, gotowy Androidowy layout tekstowego wiersza i listę. `setAdapter` pozwala ListView wyświetlić elementy. W oryginalnym ćwiczeniu metoda budowała też zmienną `wynik`, lecz jej wynik nie był użyty; wyświetlanie elementów zapewnia adapter.

### Activity Result

W `Git/2026_27_aplikacje_mobilne_l1/lab08p01` ekran główny rejestruje `ActivityResultLauncher<Intent>`. Po kliknięciu uruchamia formularz przez `launcher.launch(intent)`. Drugi ekran w przycisku OK wkłada tekst do Intent, wywołuje `setResult(RESULT_OK, intent)` i `finish()`. Przycisk Anuluj wywołuje `setResult(RESULT_CANCELED)` i `finish()`. Callback ekranu pierwszego dopisuje tekst do listy wyłącznie wtedy, gdy kod wyniku to `RESULT_OK`.

<figure class="embedded-svg" aria-label="Activity Result do ListView">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig5-title fig5-desc"><title id="fig5-title">Activity Result: od formularza do ListView</title><desc id="fig5-desc">Rzeczywisty przepływ ze wskazanego lab08p01 2026/27.</desc><defs><marker id="fig5-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">Activity Result: od formularza do ListView</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Rzeczywisty przepływ ze wskazanego lab08p01 2026/27.</text><path d="M 265.0 213.0 L 375.0 213.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig5-arrow)" /><text x="320.0" y="205.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">launch</text><path d="M 575.0 213.0 L 685.0 213.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig5-arrow)" /><text x="630.0" y="205.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">OK / Anuluj</text><path d="M 885.0 213.0 L 995.0 213.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig5-arrow)" /><text x="940.0" y="205.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">wynik</text><path d="M 996.6 256.0 L 575.0 423.3" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig5-arrow)" /><text x="785.8199999999999" y="331.6587301587301" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">tylko RESULT_OK</text><path d="M 575.0 463.0 L 685.0 463.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig5-arrow)" /><text x="630.0" y="455.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">kolekcja</text><path d="M 885.0 463.0 L 995.0 463.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig5-arrow)" /><text x="940.0" y="455.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">wiersze</text><rect x="65" y="170" width="200" height="86" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="165.0" y="202.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">MainActivity</text><text x="165.0" y="224.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">launcher.launch</text><rect x="375" y="170" width="200" height="86" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="475.0" y="202.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">MainActivity2</text><text x="475.0" y="224.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">EditText + OK/Anuluj</text><rect x="685" y="170" width="200" height="86" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="785.0" y="202.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">setResult</text><text x="785.0" y="224.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">RESULT_OK / CANCELED</text><rect x="995" y="170" width="220" height="86" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="1105.0" y="202.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">callback</text><text x="1105.0" y="224.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">sprawdza status</text><rect x="375" y="420" width="200" height="86" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="475.0" y="452.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">ArrayList&lt;String&gt;</text><text x="475.0" y="474.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">lista.add(tekst)</text><rect x="685" y="420" width="200" height="86" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="785.0" y="452.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">ArrayAdapter</text><text x="785.0" y="474.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">dane → wiersze</text><rect x="995" y="420" width="220" height="86" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="1105.0" y="452.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">ListView</text><text x="1105.0" y="474.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">setAdapter</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">RZECZYWISTY PRZEPŁYW KODU</text></svg>
<figcaption>Activity Result do ListView</figcaption>
</figure>

**Uzupełnienie API:** starsze przykłady mogą używać `startActivityForResult`, a nowszy projekt `ActivityResultLauncher`. Ucz się wariantu, który jest w konkretnej instrukcji; oba służą temu, by uruchomić ekran i otrzymać wynik, ale w nowym kodzie kieruj się aktualnym API projektu.

---

## 10. Zasoby, View Binding, Fragment, WebView i gesty

### Zasoby

Zasoby przechowują UI i dane niezależnie od logiki. `strings.xml` zawiera teksty, `colors.xml` kolory, `drawable` obrazy, `mipmap` ikony, a `layout` pliki ekranów. Odwołanie do zasobu przez `R` zmniejsza ryzyko literówek i ułatwia zmianę treści.

### View Binding

View Binding generuje obiekt, który udostępnia widoki z layoutu jako pola. Jest alternatywą wobec `findViewById`, lecz wymaga włączenia funkcji w Gradle. W kursie istnieje osobna prezentacja `08_view_binding.pdf`; sprawdź ustawienia konkretnego projektu przed użyciem. Nie mieszaj przykładu z bindingiem z klasą, która nie ma wygenerowanego bindingu.

### Fragment

Fragment jest częścią interfejsu i zachowania osadzaną w Activity. Ma własny cykl życia, w tym cykl życia widoku. Wzmianka i przykłady są w `10_fragmenty.pdf`. Gdy widok Fragmentu jest niszczony, nie przechowuj dalej referencji do jego elementów UI.

### WebView

WebView wyświetla stronę WWW wewnątrz aplikacji. Materiały obejmują osobny wykład o WebView. Ładowanie strony internetowej wymaga Internetu i odpowiedniego uprawnienia w Manifeście. Nie włączaj dodatkowych możliwości (np. JavaScript), jeśli nie są potrzebne w ćwiczeniu.

### Gesty

`GestureDetector` analizuje strumień obiektów `MotionEvent` i wywołuje callbacki takie jak `onFling`, `onScroll` lub `onLongPress`. Przykład z `lab07p01-gesty` implementuje `GestureDetector.OnGestureListener`, przekazuje zdarzenia z `onTouchEvent` do detektora, a `onFling` porównuje wartości bezwzględne `velocityX` i `velocityY`. Dominująca oś wybiera kierunek zmiany licznika. Długi nacisk zeruje licznik. Oryginalny plik ma również puste callbacki wymagane przez implementowany interfejs.

<figure class="embedded-svg" aria-label="Gest fling">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig6-title fig6-desc"><title id="fig6-title">GestureDetector: fling zmienia licznik</title><desc id="fig6-desc">Rzeczywisty mechanizm lab07p01-gesty; strzałki agregują gałęzie warunku.</desc><defs><marker id="fig6-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">GestureDetector: fling zmienia licznik</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Rzeczywisty mechanizm lab07p01-gesty; strzałki agregują gałęzie warunku.</text><path d="M 275.0 255.0 L 350.0 255.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig6-arrow)" /><text x="312.5" y="247.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">przekazanie</text><path d="M 560.0 255.0 L 635.0 255.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig6-arrow)" /><text x="597.5" y="247.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">rozpoznanie</text><path d="M 845.0 227.1 L 920.0 207.1" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig6-arrow)" /><text x="882.5" y="209.0766129032258" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">porównaj moduły</text><path d="M 1050.0 225.0 L 1050.0 340.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig6-arrow)" /><text x="1050.0" y="274.5" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">wybierz oś i znak</text><path d="M 920.0 436.6 L 760.0 490.9" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig6-arrow)" /><text x="840.0" y="455.75" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">odśwież</text><rect x="65" y="210" width="210" height="90" rx="14" fill="#f1f5f9" stroke="#475569" stroke-width="2" /><text x="170.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#0f172a">MotionEvent</text><text x="170.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#0f172a">touch stream</text><rect x="350" y="210" width="210" height="90" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="455.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">GestureDetector</text><text x="455.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">onTouchEvent(event)</text><rect x="635" y="210" width="210" height="90" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="740.0" y="244.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">onFling</text><text x="740.0" y="266.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">velocityX / velocityY</text><rect x="920" y="120" width="260" height="105" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="1050.0" y="161.5" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">Oś pozioma?</text><text x="1050.0" y="183.5" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">|velocityX| &gt; |velocityY|</text><rect x="920" y="340" width="260" height="105" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="1050.0" y="381.5" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">zmień licznik</text><text x="1050.0" y="403.5" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">±1 poziom / ±10 pion</text><rect x="500" y="490" width="260" height="90" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="630.0" y="524.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">TextView</text><text x="630.0" y="546.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">setText(licznik)</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">RZECZYWISTY PRZEPŁYW KODU</text></svg>
<figcaption>Gest fling</figcaption>
</figure>

---

## 11. Przechowywanie danych i pozostałe tematy kursu

### SharedPreferences

SharedPreferences zapisuje niewielkie wartości w parach klucz–wartość, np. ustawienie lub tekst demonstracyjnej notatki. W kursowym przykładzie `w05p02-preferenses` występują trzy operacje:

1. `getSharedPreferences("notatki", Context.MODE_PRIVATE)` otwiera plik preferencji.
2. `edit()` pobiera edytor zmian.
3. `putString("notatka", tekst)` zapisuje napis; `remove("notatka")` usuwa ten klucz.
4. `commit()` zapisuje zmiany synchronicznie i zwraca boolean. Kod wykładowcy nie sprawdza wyniku.
5. `getString("notatka", "Brak zapisanej notatki")` odczytuje wartość albo podaje wartość domyślną.

W przykładzie wszystkie zapisy pod tym samym kluczem nadpisują poprzedni tekst. `clear()` (zakomentowane w kodzie) usuwałoby wszystkie klucze w pliku, a `remove` usuwa jeden. SharedPreferences jest częścią przedmiotu; aktualna dokumentacja Android rekomenduje DataStore dla nowych potrzeb, ale DataStore nie jest tu wymagany i nie zastępuje ćwiczenia. [Android Developers: SharedPreferences](https://developer.android.com/training/data-storage/shared-preferences) (sprawdzono 15.12.2026).

<figure class="embedded-svg" aria-label="SharedPreferences">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig7-title fig7-desc"><title id="fig7-title">SharedPreferences: zapis, odczyt, usunięcie</title><desc id="fig7-desc">Rzeczywisty przepływ metod w05p02-preferenses 2026/27.</desc><defs><marker id="fig7-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">SharedPreferences: zapis, odczyt, usunięcie</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Rzeczywisty przepływ metod w05p02-preferenses 2026/27.</text><path d="M 300.0 235.0 L 380.0 235.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig7-arrow)" /><text x="340.0" y="227.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">klik Zapisz</text><path d="M 600.0 235.0 L 700.0 235.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig7-arrow)" /><text x="650.0" y="227.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">utrwal</text><path d="M 752.5 280.0 L 557.5 410.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig7-arrow)" /><text x="655.0" y="337.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">klik Odczytaj</text><path d="M 380.0 455.0 L 300.0 455.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig7-arrow)" /><text x="340.0" y="447.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">pokaż</text><path d="M 934.5 280.0 L 990.0 301.8" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig7-arrow)" /><text x="962.2727272727273" y="282.8928571428571" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">klik Usuń</text><rect x="80" y="190" width="220" height="90" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="190.0" y="224.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">EditText</text><text x="190.0" y="246.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">notatka</text><rect x="380" y="190" width="220" height="90" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="490.0" y="224.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">Editor.putString</text><text x="490.0" y="246.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">commit()</text><rect x="700" y="190" width="240" height="90" rx="14" fill="#ede9fe" stroke="#7c3aed" stroke-width="2" /><text x="820.0" y="224.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#3b0764">SharedPreferences</text><text x="820.0" y="246.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#3b0764">notatki / notatka</text><rect x="380" y="410" width="220" height="90" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="490.0" y="444.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">getString</text><text x="490.0" y="466.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">domyślny tekst</text><rect x="80" y="410" width="220" height="90" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="190.0" y="444.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">TextView</text><text x="190.0" y="466.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">setText(s)</text><rect x="990" y="300" width="220" height="90" rx="14" fill="#fee2e2" stroke="#dc2626" stroke-width="2" /><text x="1100.0" y="334.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#7f1d1d">remove(key)</text><text x="1100.0" y="356.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#7f1d1d">commit()</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">RZECZYWISTE POWIĄZANIA KODU</text></svg>
<figcaption>SharedPreferences</figcaption>
</figure>

### SQLite

Sylabus i prezentacja baz danych obejmują SQLite. To relacyjna baza lokalna: tabela ma kolumny, a rekord to wiersz. Podstawowe działania CRUD: utwórz, odczytaj, zaktualizuj i usuń. Używaj parametrów zapytania zamiast sklejania polecenia SQL z tekstem użytkownika. Nie wykonuj długich operacji bazodanowych na głównym wątku UI. W dokumentach kursu są przykłady i objaśnienia; konkretne klasy API dobieraj do projektu, bo nie we wszystkich grupach znajduje się ten sam wariant kodu.

### Dostawcy treści, GPS i uprawnienia

Sylabus wymienia Content Provider i przykłady danych urządzenia, w tym GPS oraz książkę telefoniczną. Dostęp do wrażliwych danych zależy od uprawnień i zgody użytkownika. Jeśli użytkownik odmówi, program powinien obsłużyć ten przypadek, a nie zakładać, że lokalizacja zawsze jest dostępna. Lokalnego PDF `14a_gps_google_maps.pdf` brakuje w katalogu `pdf`, choć odwołuje się do niego spis linków; dlatego nie dopisuję niezweryfikowanej instrukcji konfiguracji Google Maps API.

### Animacje i współbieżność

Karta przedmiotu wymienia `ObjectAnimator`, `AnimatorSet` i `Transition`, a także programowanie współbieżne. Animacja zmienia właściwości obiektu w czasie. Współbieżność oznacza wykonywanie pracy w sposób, który pozwala aplikacji nie blokować reakcji UI. Długie zadanie nie powinno zatrzymywać wątku interfejsu. Konkretne nowoczesne narzędzia (np. WorkManager czy coroutines) nie są wymaganiem sylabusa, jeśli nie wprowadził ich prowadzący.

### Menu, dialogi, grafika i fotografia

Menu udostępnia akcje, dialog prezentuje komunikat lub prosi o decyzję. `ImageView` wyświetla obraz, a grafiki są zasobami aplikacji. Prezentacje obejmują menu, fotografie/grafikę, podstawowe/pozostałe kontrolki i ScrollView. Sprawdź każdy układ na urządzeniu: element, który mieści się w edytorze, może wypaść poza ekran.

---

## 12. Analiza programów z materiałów

### Intenty w dwóch latach

- **2025/26:** `Git/2025-26_Prog_aplikacji_mobilnych_L2/lab08p01-intent`. `MainActivity` ma EditText i Button. `TextWatcher.afterTextChanged` porównuje tekst z `"nie"` przez `equalsIgnoreCase` i włącza lub wyłącza przycisk. Kliknięcie tworzy jawny Intent do `MainActivity2`, dodaje String pod kluczem `"odpowiedz"` i wywołuje `startActivity`. Odbiornik odczytuje `getStringExtra("odpowiedz")`, lecz w analizowanym kodzie nie pokazuje tego napisu w UI.
- **2026/27:** `Git/2026_27_aplikacje_mobilne_w_it/w07p01_intent`. `MainActivity` ma dwa przyciski. Pierwszy otwiera `MainActivity2`; drugi wywołuje `przeslij()`, która przekazuje tekst pod kluczem `dana` i liczbę pod `liczba`. `MainActivity3` pobiera extras i ustawia TextView. `MainActivity2` wywołuje `finish()` przy powrocie.

<figure class="embedded-svg" aria-label="Porównanie przepływu">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 760" role="img" aria-labelledby="fig8-title fig8-desc"><title id="fig8-title">Porównanie trzech wzorców nawigacji</title><desc id="fig8-desc">Zestawienie rzeczywistych przykładów z kartami etapów 2–3.</desc><defs><marker id="fig8-arrow" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto" markerUnits="strokeWidth"><path d="M 0 0 L 10 5 L 0 10 z" fill="#475569" /></marker></defs><rect x="0" y="0" width="1280" height="760" fill="#f8fafc" /><text x="54" y="55" font-size="28" font-family="Inter,Arial,sans-serif" font-weight="700" fill="#0f172a">Porównanie trzech wzorców nawigacji</text><text x="54" y="88" font-size="15" font-family="Inter,Arial,sans-serif" fill="#475569">Zestawienie rzeczywistych przykładów z kartami etapów 2–3.</text><path d="M 370.0 275.0 L 490.0 275.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig8-arrow)" /><text x="430.0" y="267.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">Intent wspólny</text><path d="M 790.0 275.0 L 910.0 275.0" stroke="#475569" stroke-width="2.4" fill="none" marker-end="url(#fig8-arrow)" /><text x="850.0" y="267.0" text-anchor="middle" font-size="12" font-family="Inter,Arial,sans-serif" fill="#334155">inny kontrakt wyniku</text><rect x="70" y="200" width="300" height="150" rx="14" fill="#fef3c7" stroke="#d97706" stroke-width="2" /><text x="220.0" y="253.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#78350f">2025/26</text><text x="220.0" y="275.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">Intent + TextWatcher</text><text x="220.0" y="297.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#78350f">warunkowe odblokowanie</text><rect x="490" y="200" width="300" height="150" rx="14" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2" /><text x="640.0" y="253.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#172554">2026/27</text><text x="640.0" y="275.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">Intent + 3 Activity</text><text x="640.0" y="297.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#172554">tekst i liczba</text><rect x="910" y="200" width="300" height="150" rx="14" fill="#dcfce7" stroke="#15803d" stroke-width="2" /><text x="1060.0" y="253.0" text-anchor="middle" font-size="16" font-family="Inter,Arial,sans-serif" font-weight="600" fill="#14532d">2026/27 L1</text><text x="1060.0" y="275.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">Activity Result + lista</text><text x="1060.0" y="297.0" text-anchor="middle" font-size="15" font-family="Inter,Arial,sans-serif" font-weight="400" fill="#14532d">wynik wraca callbackiem</text><line x1="54" y1="704" x2="1226" y2="704" stroke="#cbd5e1" /><text x="54" y="732" font-size="12" font-family="Inter,Arial,sans-serif" fill="#64748b">PORÓWNANIE RZECZYWISTYCH MECHANIZMÓW</text></svg>
<figcaption>Porównanie przepływu</figcaption>
</figure>

Różnica w listenerze to składnia: anonimowy obiekt `View.OnClickListener` kontra lambda. Obie rejestrują obsługę kliknięcia. Klucze extras są dowolnymi napisami, ale nadawca i odbiorca muszą użyć tego samego klucza i typu.

### Lista z wynikiem Activity

`2026_27_aplikacje_mobilne_l1/lab08p01` składa się z MainActivity z listą i formularza MainActivity2. Ekran główny rejestruje ActivityResultLauncher. Formularz po OK zwraca extra `dodany` i status `RESULT_OK`, a po Anuluj zwraca `RESULT_CANCELED`. Callback dodaje wpis tylko przy OK i wyświetla kolekcję przez ArrayAdapter/ListView. W oryginalnej metodzie `wypiszListe` jest też wyliczany String `wynik`, ale nie jest wykorzystany; aktywnym sposobem wyświetlania danych jest adapter.

### Rozwiązanie z adapterem Spinner

W `2025-26_Prog_aplikacji_mobilnych_W/w04p03` przykład korzysta z dwóch Spinnerów. Jeden ma opcje z layoutu/zasobów, drugi otrzymuje tablicę String przez ArrayAdapter. Listener obu kontrolek zmienia ten sam `TextView`, dlatego wybór w dowolnym Spinnerze może nadpisać poprzedni opis.

### SharedPreferences i lifecycle

- `2026_27_aplikacje_mobilne_w_it/w05p02-preferenses`: trzy metody zapisują, odczytują i usuwają tekst `notatka` w preferencjach.
- `2026_27_aplikacje_mobilne_w_inf/w06p01-cykl_zycia`: dopisuje nazwy callbacków do TextView, aby pokazać kolejność. To demonstracja, nie wzorzec produkcyjny.
- Warianty grup mogą mieć inne wartości, nazwy plików i stan ćwiczenia. Zawsze otwórz wskazany katalog i porównaj kod z własną kopią.

---

## 13. Kompletny przykład: porównywarka słów

To przykład dydaktyczny zgodny z zakresem kursu. Ma dwa pola, walidację, przyciski Porównaj/Reset, kolor wyniku i drugi ekran z przekazanymi danymi. Nie korzysta z technologii spoza podstaw Java/XML/Activity/Intent.

### Wygląd ekranów

<figure class="embedded-svg" aria-label="Ekran główny porównywarki">
<svg xmlns="http://www.w3.org/2000/svg" width="420" height="860" viewBox="0 0 420 860" role="img" aria-labelledby="fig9-title fig9-desc">
<title id="fig9-title">Makieta ekranu głównego porównywarki słów</title>
<desc id="fig9-desc">Telefon z dwoma polami tekstowymi, wynikiem i przyciskami Porównaj, Reset i Szczegóły.</desc>
<rect width="420" height="860" fill="#eef2f8"/>
<rect x="38" y="18" width="344" height="824" rx="42" fill="#202938"/>
<rect x="51" y="44" width="318" height="772" rx="30" fill="#ffffff"/>
<rect x="170" y="54" width="80" height="8" rx="4" fill="#aeb8c7"/>
<rect x="51" y="78" width="318" height="36" fill="#e9efff"/>
<text x="70" y="102" font-family="Arial,sans-serif" font-size="14" fill="#27364b">9:41</text>
<text x="350" y="102" text-anchor="end" font-family="Arial,sans-serif" font-size="13" fill="#27364b">●●●  ▰</text>
<rect x="51" y="114" width="318" height="64" fill="#3157a4"/>
<text x="210" y="154" text-anchor="middle" font-family="Arial,sans-serif" font-size="21" font-weight="700" fill="#ffffff">Porównywarka słów</text>
<text x="78" y="226" font-family="Arial,sans-serif" font-size="15" font-weight="700" fill="#263247">Pierwsze słowo</text>
<rect x="77" y="242" width="266" height="56" rx="8" fill="#ffffff" stroke="#73839b" stroke-width="2"/>
<text x="94" y="276" font-family="Arial,sans-serif" font-size="17" fill="#24334a">Kot</text>
<text x="78" y="335" font-family="Arial,sans-serif" font-size="15" font-weight="700" fill="#263247">Drugie słowo</text>
<rect x="77" y="351" width="266" height="56" rx="8" fill="#ffffff" stroke="#73839b" stroke-width="2"/>
<text x="94" y="385" font-family="Arial,sans-serif" font-size="17" fill="#24334a">Kot</text>
<rect x="77" y="436" width="266" height="52" rx="10" fill="#3157a4"/>
<text x="210" y="469" text-anchor="middle" font-family="Arial,sans-serif" font-size="17" font-weight="700" fill="#ffffff">Porównaj</text>
<rect x="77" y="500" width="266" height="52" rx="10" fill="#e8edf5" stroke="#aab5c5"/>
<text x="210" y="533" text-anchor="middle" font-family="Arial,sans-serif" font-size="17" font-weight="700" fill="#263247">Reset</text>
<text x="210" y="600" text-anchor="middle" font-family="Arial,sans-serif" font-size="16" font-weight="700" fill="#237a45">Wyrazy są takie same.</text>
<rect x="77" y="640" width="266" height="48" rx="10" fill="#ffffff" stroke="#3157a4" stroke-width="2"/>
<text x="210" y="670" text-anchor="middle" font-family="Arial,sans-serif" font-size="16" font-weight="700" fill="#3157a4">Szczegóły</text>
<text x="210" y="745" text-anchor="middle" font-family="Arial,sans-serif" font-size="12" fill="#66758a">Makieta poglądowa — nie zrzut ekranu</text>
<rect x="178" y="792" width="64" height="5" rx="3" fill="#778397"/>
</svg>

<figcaption>Ekran główny porównywarki</figcaption>
</figure>

*Makieta poglądowa zgodna z elementami zdefiniowanymi w `activity_main.xml`.*

<figure class="embedded-svg" aria-label="Ekran szczegółów">
<svg xmlns="http://www.w3.org/2000/svg" width="420" height="860" viewBox="0 0 420 860" role="img" aria-labelledby="fig10-title fig10-desc">
<title id="fig10-title">Makieta ekranu szczegółów porównywarki słów</title>
<desc id="fig10-desc">Telefon z nagłówkiem Szczegóły porównania, dwoma przekazanymi słowami i komunikatem o wyniku.</desc>
<rect width="420" height="860" fill="#eef2f8"/>
<rect x="38" y="18" width="344" height="824" rx="42" fill="#202938"/>
<rect x="51" y="44" width="318" height="772" rx="30" fill="#ffffff"/>
<rect x="170" y="54" width="80" height="8" rx="4" fill="#aeb8c7"/>
<rect x="51" y="78" width="318" height="36" fill="#e9efff"/>
<text x="70" y="102" font-family="Arial,sans-serif" font-size="14" fill="#27364b">9:41</text>
<text x="350" y="102" text-anchor="end" font-family="Arial,sans-serif" font-size="13" fill="#27364b">●●●  ▰</text>
<rect x="51" y="114" width="318" height="64" fill="#3157a4"/>
<text x="210" y="154" text-anchor="middle" font-family="Arial,sans-serif" font-size="21" font-weight="700" fill="#ffffff">Szczegóły porównania</text>
<text x="78" y="234" font-family="Arial,sans-serif" font-size="15" font-weight="700" fill="#263247">Pierwsze słowo</text>
<rect x="77" y="250" width="266" height="56" rx="8" fill="#f5f7fb" stroke="#aab5c5" stroke-width="1.5"/>
<text x="94" y="284" font-family="Arial,sans-serif" font-size="17" fill="#24334a">Kot</text>
<text x="78" y="343" font-family="Arial,sans-serif" font-size="15" font-weight="700" fill="#263247">Drugie słowo</text>
<rect x="77" y="359" width="266" height="56" rx="8" fill="#f5f7fb" stroke="#aab5c5" stroke-width="1.5"/>
<text x="94" y="393" font-family="Arial,sans-serif" font-size="17" fill="#24334a">Kot</text>
<rect x="77" y="450" width="266" height="82" rx="12" fill="#e6f4ea" stroke="#87bd95"/>
<text x="210" y="484" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#365542">Wynik</text>
<text x="210" y="512" text-anchor="middle" font-family="Arial,sans-serif" font-size="18" font-weight="700" fill="#237a45">Wyrazy są takie same.</text>
<text x="210" y="625" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#66758a">Dane przekazano przez Intent</text>
<text x="210" y="745" text-anchor="middle" font-family="Arial,sans-serif" font-size="12" fill="#66758a">Makieta poglądowa — nie zrzut ekranu</text>
<rect x="178" y="792" width="64" height="5" rx="3" fill="#778397"/>
</svg>

<figcaption>Ekran szczegółów</figcaption>
</figure>

*Makieta poglądowa zgodna z elementami zdefiniowanymi w `activity_result.xml`.*

```mermaid
flowchart LR
 A[MainActivity: wpisz dwa wyrazy] --> B{Oba pola uzupełnione?}
 B -->|Nie| C[Toast z komunikatem]
 B -->|Tak| D[Porównaj przez equals]
 D --> E[Pokaż wynik i kolor]
 E --> F[Opcjonalnie: Intent do ResultActivity]
 F --> G[Odczytaj extras i pokaż szczegóły]
```

<figure class="embedded-svg" aria-label="Przepływ między ekranami">
<svg xmlns="http://www.w3.org/2000/svg" width="900" height="320" viewBox="0 0 900 320" role="img" aria-labelledby="fig11-title fig11-desc">
<title id="fig11-title">Przejście między ekranami porównywarki</title>
<desc id="fig11-desc">MainActivity waliduje i porównuje słowa, a następnie uruchamia ResultActivity jawny Intentem z dwoma danymi.</desc>
<rect width="900" height="320" fill="#f5f7fb"/>
<text x="450" y="44" text-anchor="middle" font-family="Arial,sans-serif" font-size="24" font-weight="700" fill="#263247">Przepływ między ekranami</text>
<rect x="52" y="92" width="220" height="138" rx="18" fill="#ffffff" stroke="#3157a4" stroke-width="3"/>
<text x="162" y="128" text-anchor="middle" font-family="Arial,sans-serif" font-size="18" font-weight="700" fill="#263247">MainActivity</text>
<text x="162" y="159" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#46566d">Pobiera dwa słowa</text>
<text x="162" y="183" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#46566d">sprawdza puste pola</text>
<text x="162" y="207" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#46566d">i pokazuje wynik</text>
<line x1="286" y1="161" x2="594" y2="161" stroke="#3157a4" stroke-width="4"/>
<polygon points="594,161 575,150 575,172" fill="#3157a4"/>
<rect x="346" y="106" width="190" height="42" rx="12" fill="#e8edf8"/>
<text x="441" y="133" text-anchor="middle" font-family="Arial,sans-serif" font-size="15" font-weight="700" fill="#263247">Intent + putExtra</text>
<text x="441" y="194" text-anchor="middle" font-family="Arial,sans-serif" font-size="13" fill="#46566d">„pierwsze”, „drugie”</text>
<rect x="620" y="92" width="228" height="138" rx="18" fill="#ffffff" stroke="#237a45" stroke-width="3"/>
<text x="734" y="128" text-anchor="middle" font-family="Arial,sans-serif" font-size="18" font-weight="700" fill="#263247">ResultActivity</text>
<text x="734" y="159" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#46566d">getIntent()</text>
<text x="734" y="183" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#46566d">getStringExtra()</text>
<text x="734" y="207" text-anchor="middle" font-family="Arial,sans-serif" font-size="14" fill="#46566d">wyświetla przekazane dane</text>
<text x="450" y="278" text-anchor="middle" font-family="Arial,sans-serif" font-size="13" fill="#66758a">Wynik kliknięcia Szczegóły; przy pustym polu aplikacja pokazuje Toast i nie przechodzi dalej.</text>
</svg>

<figcaption>Przepływ między ekranami</figcaption>
</figure>

*Diagram pokazuje, jakie dane przekazuje jawny Intent do drugiej Activity.*

### Utworzenie projektu

1. W Android Studio wybierz **New Project** i szablon **Empty Views Activity**.
2. Ustaw język Java. Nazwij projekt `PorownywarkaSlow`, pakiet `com.example.porownywarkaslow`.
3. Upewnij się, że moduł ma zależności AppCompat i ConstraintLayout. W repozytorium kursowym 2026/27 występują wersje AppCompat 1.8.0 i ConstraintLayout 2.2.2 w `gradle/libs.versions.toml`; w nowym projekcie zachowaj wersje wygenerowane przez Android Studio, jeśli są nowsze lub inaczej zapisane.
4. W `app/src/main/java/com/example/porownywarkaslow/` zachowaj `MainActivity.java`, dodaj `ResultActivity.java`.
5. W `app/src/main/res/layout/` przygotuj `activity_main.xml` i `activity_result.xml`.
6. Zachowaj wygenerowane pliki Gradle, wrapper, motywy i katalog `values`. Poniższe pliki źródłowe są kompletne dla logiki i UI; nie kopiuj ustawień SDK z innej grupy.

### `MainActivity.java`

```java
package com.example.porownywarkaslow;

import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    public static final String EXTRA_SLOWO_A = "com.example.porownywarkaslow.SLOWO_A";
    public static final String EXTRA_SLOWO_B = "com.example.porownywarkaslow.SLOWO_B";
    public static final String EXTRA_ROWNE = "com.example.porownywarkaslow.ROWNE";

    private EditText poleA;
    private EditText poleB;
    private TextView wynik;
    private Button buttonSzczegoly;
    private String ostatnieA = "";
    private String ostatnieB = "";
    private boolean ostatnieRowne;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        poleA = findViewById(R.id.pole_a);
        poleB = findViewById(R.id.pole_b);
        wynik = findViewById(R.id.wynik);
        Button buttonPorownaj = findViewById(R.id.button_porownaj);
        buttonSzczegoly = findViewById(R.id.button_szczegoly);
        Button buttonReset = findViewById(R.id.button_reset);

        buttonPorownaj.setOnClickListener(v -> porownaj());
        buttonSzczegoly.setOnClickListener(v -> pokazSzczegoly());
        buttonReset.setOnClickListener(v -> wyczysc());
    }

    private void porownaj() {
        String a = poleA.getText().toString().trim();
        String b = poleB.getText().toString().trim();

        if (a.isEmpty() || b.isEmpty()) {
            Toast.makeText(this, "Wpisz oba wyrazy", Toast.LENGTH_SHORT).show();
            wynik.setText("Uzupełnij oba pola");
            wynik.setTextColor(getColor(R.color.neutral_ink));
            buttonSzczegoly.setEnabled(false);
            return;
        }

        ostatnieA = a;
        ostatnieB = b;
        ostatnieRowne = a.equals(b);

        if (ostatnieRowne) {
            wynik.setText("Wyrazy są takie same");
            wynik.setTextColor(getColor(R.color.result_green));
        } else {
            wynik.setText("Wyrazy są różne");
            wynik.setTextColor(getColor(R.color.result_red));
        }
        buttonSzczegoly.setEnabled(true);
    }

    private void pokazSzczegoly() {
        Intent intent = new Intent(MainActivity.this, ResultActivity.class);
        intent.putExtra(EXTRA_SLOWO_A, ostatnieA);
        intent.putExtra(EXTRA_SLOWO_B, ostatnieB);
        intent.putExtra(EXTRA_ROWNE, ostatnieRowne);
        startActivity(intent);
    }

    private void wyczysc() {
        poleA.setText("");
        poleB.setText("");
        wynik.setText("Wynik pojawi się tutaj");
        wynik.setTextColor(getColor(R.color.neutral_ink));
        buttonSzczegoly.setEnabled(false);
        ostatnieA = "";
        ostatnieB = "";
        ostatnieRowne = false;
    }
}
```

### `ResultActivity.java`

```java
package com.example.porownywarkaslow;

import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

public class ResultActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_result);

        TextView slowoA = findViewById(R.id.szczegoly_a);
        TextView slowoB = findViewById(R.id.szczegoly_b);
        TextView wynikSzczegoly = findViewById(R.id.szczegoly_wynik);
        Button buttonWroc = findViewById(R.id.button_wroc);

        String a = getIntent().getStringExtra(MainActivity.EXTRA_SLOWO_A);
        String b = getIntent().getStringExtra(MainActivity.EXTRA_SLOWO_B);
        boolean rowne = getIntent().getBooleanExtra(MainActivity.EXTRA_ROWNE, false);

        if (a == null) a = "";
        if (b == null) b = "";
        slowoA.setText("Pierwszy wyraz: " + a);
        slowoB.setText("Drugi wyraz: " + b);
        wynikSzczegoly.setText(rowne ? "Wynik: takie same" : "Wynik: różne");

        buttonWroc.setOnClickListener(v -> finish());
    }
}
```

### `activity_main.xml`

Wklej w `app/src/main/res/layout/activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">
    <TextView
        android:id="@+id/tytul"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Porównywarka słów"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <EditText
        android:id="@+id/pole_a"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Pierwszy wyraz"
        android:inputType="text"
        app:layout_constraintTop_toBottomOf="@id/tytul"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <EditText
        android:id="@+id/pole_b"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Drugi wyraz"
        android:inputType="text"
        app:layout_constraintTop_toBottomOf="@id/pole_a"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <Button
        android:id="@+id/button_porownaj"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Porównaj"
        app:layout_constraintTop_toBottomOf="@id/pole_b"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <TextView
        android:id="@+id/wynik"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="Wynik pojawi się tutaj"
        android:textSize="18sp"
        app:layout_constraintTop_toBottomOf="@id/button_porownaj"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <Button
        android:id="@+id/button_szczegoly"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Szczegóły"
        android:enabled="false"
        app:layout_constraintTop_toBottomOf="@id/wynik"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/button_reset" />
    <Button
        android:id="@+id/button_reset"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Reset"
        app:layout_constraintTop_toTopOf="@id/button_szczegoly"
        app:layout_constraintStart_toEndOf="@id/button_szczegoly"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

### `activity_result.xml`

Wklej w `app/src/main/res/layout/activity_result.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="20dp">
    <TextView
        android:id="@+id/tytul_szczegoly"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Szczegóły porównania"
        android:textSize="22sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <TextView
        android:id="@+id/szczegoly_a"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:textSize="18sp"
        app:layout_constraintTop_toBottomOf="@id/tytul_szczegoly"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <TextView
        android:id="@+id/szczegoly_b"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:textSize="18sp"
        app:layout_constraintTop_toBottomOf="@id/szczegoly_a"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <TextView
        android:id="@+id/szczegoly_wynik"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:textSize="20sp"
        app:layout_constraintTop_toBottomOf="@id/szczegoly_b"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <Button
        android:id="@+id/button_wroc"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Wróć"
        app:layout_constraintTop_toBottomOf="@id/szczegoly_wynik"
        app:layout_constraintStart_toStartOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

### `colors.xml`

W `app/src/main/res/values/colors.xml` dodaj kolory (zachowaj istniejące inne wpisy):

```xml
<resources>
    <color name="neutral_ink">#263238</color>
    <color name="result_green">#15803D</color>
    <color name="result_red">#B91C1C</color>
</resources>
```

Jeżeli ten plik już zawiera `<resources>`, wstaw tylko trzy elementy `<color>` do istniejącego korzenia, nie dodawaj drugiego korzenia.

### Manifest

W `AndroidManifest.xml` zadeklaruj obie Activity wewnątrz `<application>`. Zachowaj nazwę motywu wygenerowaną przez projekt:

```xml
<activity
    android:name=".ResultActivity"
    android:exported="false" />
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

Manifest musi mieć element główny `<manifest>` i `<application>`. `MainActivity` ma filtr uruchomieniowy; `ResultActivity` jest dostępna tylko wewnątrz aplikacji. Atrybut `android:exported` jest wymagany przy komponencie z filtrem w nowym target SDK.

### Jak aplikacja działa

1. `onCreate` ładuje `activity_main.xml` przez `setContentView`.
2. `findViewById` łączy pola Java z ID w XML.
3. Kliknięcie Porównaj wywołuje `porownaj()`.
4. Metoda pobiera tekst i najpierw sprawdza puste pola.
5. `equals` porównuje zawartość. Wielkość liter ma znaczenie.
6. Wynik ustawia tekst i kolor; przycisk Szczegóły zostaje aktywowany.
7. Szczegóły uruchamiają `ResultActivity` przez jawny Intent z trzema extras.
8. Druga Activity odczytuje extras i pokazuje napisy. Wróć wywołuje `finish()`.
9. Reset czyści oba pola, wynik i zapamiętany stan.

### Android Studio: budowa i sprawdzenie

1. W Project > Android otwórz `app > java > com.example.porownywarkaslow`.
2. Otwórz `MainActivity.java`; zastąp zawartość klasą podaną wyżej, sprawdzając deklarację pakietu.
3. Prawym przyciskiem kliknij pakiet > **New > Java Class**, nazwij `ResultActivity`, wklej kod.
4. Otwórz `app > res > layout > activity_main.xml`; wklej XML. Utwórz `activity_result.xml` przez kliknięcie prawym na `layout` > **New > Layout Resource File**.
5. Otwórz `values/colors.xml` i dodaj kolory do istniejącego `<resources>`.
6. Otwórz `manifests/AndroidManifest.xml`; dodaj deklarację ResultActivity i sprawdź launcher.
7. Sprawdź zależności w `app/build.gradle(.kts)`. Jeśli nie ma AppCompat/ConstraintLayout, użyj wersji wybranych przez aktualny szablon lub wersji z przykładowego projektu kursowego. Nie zmieniaj numerów SDK bez potrzeby.
8. Poczekaj na Gradle Sync, uruchom `app` na emulatorze i sprawdź przypadki z listy testów w rozdziale 16.

Kod sprawdzono statycznie przez zgodność nazw klas, pakietu, ID i extras. Nie uruchomiono go w Android Studio/emulatorze w tej sesji.

---

## 14. Rozwiązanie kolokwium 1: porównanie wyrazów

### Treść zadania A
Z fotografii `test_lab/received_1949973459325737.jpeg`: wykonać layout typu ConstraintLayout według rysunku; wprowadzać wyrazy w pola a i b; po kliknięciu „porównaj” pokazać, czy są takie same; obsłużyć puste pola; przycisk reset czyści pola tekstowe; wynik zielony przy zgodności, czerwony przy różnicy; dodatkowo Activity ma mieć poziomy layout.

Treść przepisano z obrazu. Nazwa przycisku reset i oznaczenia pól są czytelne. Dodatkowe wymaganie „poziomy layout” interpretuję jako sprawdzenie Activity w orientacji landscape; sama fotografia nie określa wymiarów elementów ani tego, czy trzeba blokować orientację. Nie ustawiam blokady orientacji.

### Zagadnienia
ConstraintLayout i ID, EditText/Button/TextView, `findViewById`, listener, `getText`, `toString`, `trim`, `isEmpty`, `equals`, `if/else`, `setText`, `setTextColor`, reset i uruchomienie w orientacji poziomej.

### Kompletne rozwiązanie
Kod `MainActivity.java` i `activity_main.xml` z rozdziału 13 spełnia polecenie porównania, pustych danych, resetu i kolorów. Przycisk „Szczegóły” jest dodatkiem dydaktycznym; można go pominąć wraz z ResultActivity, jeśli rozwiązujesz wyłącznie test. Przetestuj zgodność wielkości liter zgodnie z przyjętą interpretacją: `Kot` i `kot` są różne, ponieważ użyto `equals`.

### Dlaczego walidacja jest pierwsza?
Gdy pole jest puste, nie wykonujemy porównania i nie wyświetlamy wyniku „różne”, bo braku danych nie należy mylić z dwiema różnymi wartościami. `return` kończy metodę po komunikacie. Reset przywraca stan początkowy i ponownie blokuje przycisk szczegółów.

### Typowe błędy

- `==` zamiast `equals` dla String.
- Pobranie tekstu przed `setContentView` albo użycie błędnego ID.
- Pominięcie walidacji jednego z pól.
- Zmiana koloru bez ustawienia nowego tekstu.
- Reset pola, ale pozostawienie starego wyniku.
- Brak sprawdzenia ekranu w landscape.

---

## 15. Rozwiązanie kolokwium 1: działania na liczbach

### Treść zadania B
Z fotografii `test_lab/received_3009203586111499.jpeg`: layout ConstraintLayout; dwa pola tekstowe a i b na liczby; cztery przyciski `+`, `−`, `*`, `/`; po kliknięciu właściwego przycisku ma wyświetlić się wynik; puste pole ma pokazać komunikat; wynik dodatni ma być zielony, ujemny czerwony; dodatkowo Activity ma mieć poziomy layout.

Tekst na zdjęciu nie rozstrzyga zachowania dla zera, liczby niepoprawnej ani dzielenia przez zero. Rozwiązanie niżej jawnie obsługuje te przypadki: pokazuje komunikat dla błędnego wejścia, nie wykonuje dzielenia przez zero, a wynik 0 prezentuje neutralnym kolorem.

### `CalculatorActivity.java`

Utwórz klasę w pakiecie aplikacji. Użyj layoutu `activity_calculator.xml` z ID podanymi niżej.

```java
package com.example.kalkulator;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class CalculatorActivity extends AppCompatActivity {
    private EditText poleA;
    private EditText poleB;
    private TextView wynik;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_calculator);

        poleA = findViewById(R.id.pole_a);
        poleB = findViewById(R.id.pole_b);
        wynik = findViewById(R.id.wynik);

        Button plus = findViewById(R.id.button_plus);
        Button minus = findViewById(R.id.button_minus);
        Button razy = findViewById(R.id.button_razy);
        Button dziel = findViewById(R.id.button_dziel);

        plus.setOnClickListener(v -> wykonaj('+'));
        minus.setOnClickListener(v -> wykonaj('-'));
        razy.setOnClickListener(v -> wykonaj('*'));
        dziel.setOnClickListener(v -> wykonaj('/'));
    }

    private void wykonaj(char dzialanie) {
        String tekstA = poleA.getText().toString().trim();
        String tekstB = poleB.getText().toString().trim();

        if (tekstA.isEmpty() || tekstB.isEmpty()) {
            Toast.makeText(this, "Wpisz obie liczby", Toast.LENGTH_SHORT).show();
            return;
        }

        final double a;
        final double b;
        try {
            a = Double.parseDouble(tekstA);
            b = Double.parseDouble(tekstB);
        } catch (NumberFormatException e) {
            Toast.makeText(this, "Wpisz poprawne liczby", Toast.LENGTH_SHORT).show();
            return;
        }

        if (dzialanie == '/' && b == 0.0) {
            Toast.makeText(this, "Nie można dzielić przez zero", Toast.LENGTH_SHORT).show();
            return;
        }

        double rezultat;
        switch (dzialanie) {
            case '+': rezultat = a + b; break;
            case '-': rezultat = a - b; break;
            case '*': rezultat = a * b; break;
            case '/': rezultat = a / b; break;
            default:
                Toast.makeText(this, "Nieznane działanie", Toast.LENGTH_SHORT).show();
                return;
        }

        wynik.setText("Wynik: " + rezultat);
        if (rezultat > 0) {
            wynik.setTextColor(getColor(R.color.result_green));
        } else if (rezultat < 0) {
            wynik.setTextColor(getColor(R.color.result_red));
        } else {
            wynik.setTextColor(getColor(R.color.neutral_ink));
        }
    }
}
```

### `activity_calculator.xml`

Użyj ConstraintLayout i ID zgodnych z `findViewById`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">
    <TextView
        android:id="@+id/tytul"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Kalkulator"
        android:textSize="24sp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <EditText
        android:id="@+id/pole_a"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Liczba a"
        android:inputType="numberDecimal|numberSigned"
        app:layout_constraintTop_toBottomOf="@id/tytul"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <EditText
        android:id="@+id/pole_b"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Liczba b"
        android:inputType="numberDecimal|numberSigned"
        app:layout_constraintTop_toBottomOf="@id/pole_a"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
    <Button
        android:id="@+id/button_plus"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="+"
        app:layout_constraintTop_toBottomOf="@id/pole_b"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/button_minus" />
    <Button
        android:id="@+id/button_minus"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="−"
        app:layout_constraintTop_toTopOf="@id/button_plus"
        app:layout_constraintStart_toEndOf="@id/button_plus"
        app:layout_constraintEnd_toStartOf="@id/button_razy" />
    <Button
        android:id="@+id/button_razy"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="*"
        app:layout_constraintTop_toTopOf="@id/button_plus"
        app:layout_constraintStart_toEndOf="@id/button_minus"
        app:layout_constraintEnd_toStartOf="@id/button_dziel" />
    <Button
        android:id="@+id/button_dziel"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="/"
        app:layout_constraintTop_toTopOf="@id/button_plus"
        app:layout_constraintStart_toEndOf="@id/button_razy"
        app:layout_constraintEnd_toEndOf="parent" />
    <TextView
        android:id="@+id/wynik"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="Wynik pojawi się tutaj"
        android:textSize="20sp"
        app:layout_constraintTop_toBottomOf="@id/button_plus"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

W manifeście oznacz CalculatorActivity jako element aplikacji. Jeśli jest to jedyny ekran uruchamiany z ikony, przenieś filtr `MAIN`/`LAUNCHER` na nią; jeśli dodałeś ją do istniejącego projektu, uruchom ją z ekranu startowego. Testuj w portrait i landscape.

### Jak działa metoda `wykonaj`

Metoda dostaje znak działania. Najpierw pobiera oba pola, usuwa skrajne spacje i odrzuca puste wejście. Następnie `Double.parseDouble` zamienia tekst na liczbę; blok `try/catch` przechwytuje niepoprawny zapis. Przed dzieleniem sprawdzany jest dzielnik. `switch` wybiera jedną operację. Na końcu tekst wyniku jest ustawiany w TextView, a kolor wynika ze znaku liczby. Każdy z czterech przycisków wywołuje tę samą metodę z innym znakiem.

**Uwaga o separatorze dziesiętnym:** `Double.parseDouble` w tym prostym przykładzie oczekuje kropki dziesiętnej. Można wpisywać liczby całkowite, które wystarczają do testu; obsługa lokalnego przecinka wymagałaby dodatkowego przetworzenia.

---

## 16. Debugowanie i plan testowania

### Gdzie szukać błędu

1. Jeśli Gradle Sync nie działa, otwórz Build Output i przeczytaj pierwszy błąd.
2. Jeśli XML się nie kompiluje, sprawdź nazwę pliku, zamknięcie tagów i wskazaną linię.
3. Jeśli aplikacja zamyka się podczas działania, otwórz Logcat i szukaj `FATAL EXCEPTION`.
4. Odczytaj typ wyjątku i pierwszą linię stack trace wskazującą pakiet własnego kodu.
5. Sprawdź, czy właściwy layout został załadowany przed `findViewById`, oraz czy ID istnieje.
6. Zmieniaj jedną rzecz naraz i ponownie uruchamiaj aplikację.

### Plan testów porównywarki

| Przypadek | Oczekiwane zachowanie |
|---|---|
| oba pola puste | komunikat o wymaganych danych; brak wyniku porównania |
| tylko a puste | komunikat; szczegóły zablokowane |
| tylko b puste | komunikat; szczegóły zablokowane |
| identyczne teksty | komunikat „takie same”, kolor zielony |
| różne teksty | komunikat „różne”, kolor czerwony |
| te same litery o różnej wielkości | różne, bo użyto `equals` |
| Reset po wyniku | pola i wynik wyczyszczone, szczegóły zablokowane |
| kliknięcie Szczegóły | nowa Activity pokazuje dane przekazane przez Intent |
| obrót do poziomu | elementy pozostają osiągalne; w razie potrzeby przewiń ekran |

### Plan testów kalkulatora

Sprawdź każdą operację na liczbach dodatnich, wynik ujemny dla odejmowania, pusty pierwszy/drugi input, tekst niebędący liczbą, dzielenie przez zero i wynik zero. W orientacji poziomej sprawdź dostępność wszystkich przycisków.

---

## 17. Słownik i lista do samodzielnej kontroli

### Słownik

- **Activity** — komponent Android odpowiadający ekranowi aplikacji.
- **Adapter** — łączy dane z widokami wierszy listy lub Spinnera.
- **AndroidManifest.xml** — plik deklarujący komponenty i konfigurację aplikacji.
- **Callback** — metoda wywoływana później przez system lub listener przy zdarzeniu.
- **ConstraintLayout** — kontener rozmieszczający widoki przez zestaw ograniczeń.
- **Context** — dostęp do środowiska aplikacji, zasobów i operacji systemowych.
- **EditText** — pole, do którego użytkownik wpisuje tekst.
- **Extra** — wartość zapisana w Intent pod kluczem.
- **Intent** — obiekt opisujący przejście lub żądanie dla komponentu Android.
- **Listener** — kod, który reaguje na kliknięcie lub inne zdarzenie.
- **Manifest** — deklaracje aplikacji odczytywane przez system.
- **Resource / zasób** — plik lub wartość aplikacji dostępna przez `R`.
- **SharedPreferences** — prosty magazyn lokalnych par klucz–wartość.
- **View** — element interfejsu, np. przycisk albo pole tekstowe.
- **ViewGroup** — widok-kontener, który rozmieszcza inne widoki.
- **XML** — język znaczników używany do deklarowania layoutów i zasobów.

### Checklista

- Potrafię otworzyć cały projekt, zsynchronizować Gradle i uruchomić aplikację.
- Potrafię odnaleźć Activity, layout, Manifest i zasoby.
- Rozumiem typy danych, warunki, pętle, metody, klasy i obiekty użyte w przykładach.
- Potrafię dopasować ID w XML do `findViewById`.
- Potrafię napisać listener, pobrać i zwalidować wejście.
- Rozumiem `onCreate`, `onStart`, `onResume`, `onPause`, `onStop` i `onDestroy`.
- Potrafię uruchomić drugą Activity przez Intent i przekazać extras.
- Rozumiem adapter, ListView/Spinner, SharedPreferences i SQLite na poziomie materiałów kursu.
- Potrafię rozwiązać oba typy zadań z kolokwium i przetestować przypadki brzegowe.
- Potrafię otworzyć Build Output i Logcat oraz znaleźć przyczynę błędu.

---

## 18. Źródła i informacje uzupełnione

### Materiały przedmiotu

- Sylabus: `sylabus/B1-15_Programowanie_aplikacji_mobilnych_ST.pdf`.
- 21 lokalnych PDF: katalog `pdf/`; wykaz i ograniczenia lokalnego zestawu w `NOTATKA/01_NOTATKI_PROJEKTOWE/03_WYKAZ_PREZENTACJI.md`.
- Repozytoria: katalog `Git/`; zestawienia i przykłady wymienione w rozdziale 12.
- Kolokwia: `test_lab/received_1949973459325737.jpeg` i `test_lab/received_3009203586111499.jpeg`.
- Wcześniejsze syntezy: mapa, notatki, podręczniki i raporty w `NOTATKA/` oraz etapach 2–4. Etap 3 wprost wskazuje, że nie wszystkie warianty kodu zostały zanalizowane linijka po linijce; podręcznik nie przypisuje niezweryfikowanych implementacji prowadzącemu.
- Atlas: 26 plików SVG w `NOTATKA/07_ATLAS_GRAFICZNY_SVG/`; grafiki wstawiono przy odpowiednich tematach.

### Dokumentacja aktualności

Poniższe strony sprawdzono 15.12.2026. Służą do potwierdzenia aktualnych kliknięć i zachowania API; nie rozszerzają zakresu kursu.

- [Android Studio: tworzenie projektu](https://developer.android.com/studio/projects/create-project) — New Project, konfiguracja projektu i otwarcie/import.
- [Android Studio: Device Manager i AVD](https://developer.android.com/studio/run/managing-avds) — tworzenie emulatora.
- [Android Developers: layouts w Views](https://developer.android.com/develop/ui/views/layout/declaring-layout) — XML, View/ViewGroup, `setContentView` i adaptery.
- [Android Developers: Activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle) — callbacki i typowe przejścia.
- [Android Developers: Intents](https://developer.android.com/guide/components/intents-filters) — jawne/niejawne Intenty, akcje i extras.
- [Android Developers: SharedPreferences](https://developer.android.com/training/data-storage/shared-preferences) — prosty magazyn klucz–wartość; dokumentacja obecnie wskazuje DataStore jako preferowane rozwiązanie dla nowych potrzeb. W tym kursie ćwiczenie SharedPreferences pozostaje wymagane, bo wynika z sylabusa i materiałów.

---

## Zakres sprawdzenia tego dokumentu

Nazwy pakietów, klas, ID, klucze Intent i zależności przykładowej aplikacji sprawdzono statycznie względem kodu w dokumencie. Nie uruchomiono projektu w Android Studio ani na emulatorze. Zdjęcia obu testów odczytano wzrokowo. Pełny audyt wszystkich klas i wariantów z 13 zestawów repozytoriów nie został wykonany na wcześniejszych etapach; dlatego podręcznik opisuje tematy potwierdzone i jawnie sygnalizuje brak lokalnej prezentacji GPS/Google Maps.
