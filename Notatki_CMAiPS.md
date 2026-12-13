---
title: "Cyfrowe metody analizy i przetwarzania sygnałów — notatki"
date: 2026-12-13
---

# Cyfrowe metody analizy i przetwarzania sygnałów

<a id="spis-tresci"></a>

## Spis treści

- [Sygnały, widmo i korelacja](#sig-chapter)
  - [Klasyfikacja sygnałów](#sig-1)
  - [Wielkości czasowe i operacje](#sig-2)
  - [Transformata Fouriera](#sig-3)
  - [Energia i moc w obu dziedzinach](#sig-4)
  - [Korelacja](#sig-5)
- [Sygnały losowe i rozkłady prawdopodobieństwa](#prob-chapter)
  - [Zdarzenia i prawdopodobieństwo](#prob-1)
  - [Rozkłady dyskretne](#prob-2)
  - [Rozkłady ciągłe](#prob-3)
  - [Parametry rozkładu](#prob-4)
  - [Rozkład normalny i zakłócenia](#prob-5)
- [Próbkowanie, aliasing i kwantowanie](#sampling-chapter)
  - [Próbkowanie](#sampling-1)
  - [Twierdzenie o próbkowaniu i aliasing](#sampling-2)
  - [Kwantowanie i kodowanie](#sampling-3)
  - [Praktyczny tor A/C](#sampling-4)
- [Doprecyzowania do wzorów i założeń](#doprecyzowania)
- [Źródła](#zakres-zrodel)

## Sygnały, widmo i korelacja

<a id="sig-chapter"></a>

<a id="sig-1"></a>

### Klasyfikacja sygnałów

Sygnał **deterministyczny** opisuje się funkcją lub regułą, która pozwala obliczyć jego wartość w każdej chwili. **Sygnał losowy** jest pojedynczą realizacją procesu, którego przyszłego przebiegu nie da się dokładnie przewidzieć; jego cechy opisuje się za pomocą prawdopodobieństw, średnich i funkcji korelacji. Rodzinę zmiennych losowych indeksowanych czasem nazywa się **procesem stochastycznym**, a jej konkretne przebiegi są realizacjami tego procesu.

W notatkach z wykładu rozróżnienie wiąże się także z zakresem informacji dostępnej odbiorcy. To użyteczna intuicja, ale w modelowaniu deterministyczność opisuje sposób przedstawienia sygnału, a nie sam fakt, czy ktoś zna jego treść. Ten sam przebieg może być znany w jednym zadaniu, a nieznany w innym.

<a id="sig-2"></a>

### Wielkości czasowe i operacje

Dla sygnału rzeczywistego $x(t)$ wartość średnia po przedziale symetrycznym wynosi

$$
\overline{x}=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}x(t)\,dt.
$$

Wartość średniokwadratowa oraz wartość skuteczna są równe

$$
\overline{x^2}=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}x^2(t)\,dt,
\qquad
x_{\mathrm{sk}}=\sqrt{\overline{x^2}}.
$$

Wartość średnia zachowuje znak przebiegu; wartość skuteczna jest pierwiastkiem ze średniej kwadratu. Dla napięcia na rezystorze wartość skuteczna odpowiada takiej wartości napięcia stałego, która wydziela tę samą moc średnią.

Dla ciągłego sygnału $x(t)$ oraz ciągu dyskretnego $x[n]$ odpowiadające sobie wielkości definiuje się następująco.

**Wartość średnia:**

$$
\overline{x}=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}x(t)\,dt.
$$

$$
\overline{x}=\lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N}x[n].
$$

**Energia:**

$$
E_x=\int_{-\infty}^{\infty}|x(t)|^2\,dt.
$$

$$
E_x=\sum_{n=-\infty}^{\infty}|x[n]|^2.
$$

**Moc średnia:**

$$
P_x=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}|x(t)|^2\,dt.
$$

$$
P_x=\lim_{N\to\infty}\frac{1}{2N+1}\sum_{n=-N}^{N}|x[n]|^2.
$$

W zapisie dyskretnym energia i moc są wielkościami dla ciągu próbek; jeśli uwzględnia się fizyczny odstęp próbkowania, przeliczenie na energię lub moc sygnału ciągłego wymaga czynnika zależnego od $T_s$.

Dla jednowymiarowego ciągu dyskretnego można wykonywać działania punktowe: dodawanie, odejmowanie, mnożenie i dzielenie próbek oraz przesunięcia o całkowitą liczbę indeksów. Podstawowe operacje używane w cyfrowym przetwarzaniu sygnałów to także różnica, suma skumulowana i **splot dyskretny**:

$$
y[n]=(x*h)[n]=\sum_{k=-\infty}^{\infty}x[k]h[n-k].
$$

W notatkach wykładowych wymieniono również różniczkowanie, całkowanie oraz transformaty Laplace'a i Hilberta w ujęciu teorii dystrybucji. Taki zapis wymaga określenia modelu sygnału, np. reprezentacji ciągu przez impulsy; w standardowej analizie ciągów stosuje się definicje dyskretne i odpowiednie transformaty.

<a id="sig-3"></a>

### Transformata Fouriera

Transformata Fouriera rozkłada sygnał na składowe zespolone o różnych pulsacjach. Dla sygnału o odpowiednich warunkach zbieżności para transformacji w konwencji wykładowej ma postać

$$
X(\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}\,dt,
\qquad
x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(\omega)e^{j\omega t}\,d\omega.
$$

Tutaj $t$ oznacza czas w sekundach, $f$ — częstotliwość w hercach, $\omega=2\pi f$ — pulsację w rad/s, a $j^2=-1$.

Widmo zespolone można rozłożyć na moduł i fazę:

$$
X(\omega)=|X(\omega)|e^{j\arg X(\omega)}.
$$

Moduł $|X(\omega)|$ jest widmem amplitudowym, a argument $\arg X(\omega)$ — widmem fazowym. Do odtworzenia sygnału potrzebne są oba: ta sama amplituda widma przy innej fazie może dać inny przebieg czasowy.

Dla sygnału aperiodycznego o skończonej energii widmo jest zwykle funkcją ciągłą. Sygnał okresowy opisuje się szeregiem Fouriera, a jego widmo składa się z linii przy częstotliwościach harmonicznych. Widmo nie jest na ogół „okresową funkcją” częstotliwości; periodyczność pojawia się w widmie dyskretnego ciągu, którego DTFT jest okresowa względem częstotliwości.

<a id="sig-4"></a>

### Energia i moc w obu dziedzinach

Sygnał o skończonej energii spełnia twierdzenie Parsevala:

$$
E_x=\int_{-\infty}^{\infty}|x(t)|^2dt
=\frac{1}{2\pi}\int_{-\infty}^{\infty}|X(\omega)|^2d\omega.
$$

Dla sygnałów rzeczywistych $|x(t)|^2=x^2(t)$, jak w zapisie ze slajdów. Czynnik $1/(2\pi)$ wynika z użytej konwencji transformaty i całkowania po pulsacji.

Sygnały okresowe lub trwające długo mogą mieć nieskończoną energię, ale skończoną moc średnią. Ograniczony czasowo fragment sygnału oznaczmy $x_T(t)$, a jego transformatę — $X_T(\omega)$. Widmowa gęstość mocy w tej konwencji jest opisana przez

$$
S_x(\omega)=\lim_{T\to\infty}\frac{|X_T(\omega)|^2}{2T},
\qquad
P_x=\frac{1}{2\pi}\int_{-\infty}^{\infty}S_x(\omega)\,d\omega.
$$

Granice w tych wzorach należy rozumieć w odpowiednim sensie, w szczególności gdy widmo zawiera linie. W analizie praktycznej wykorzystuje się skończony fragment i okno; jego widmo jest estymacją widma sygnału, a nie dokładnym transformatem nieskończonego przebiegu.

<a id="sig-5"></a>

### Korelacja

**Autokorelacja** porównuje sygnał z jego przesuniętą kopią. Dla sygnału rzeczywistego o istniejącej średniej czasowej:

$$
R_{xx}(\tau)=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}x(t)x(t+\tau)\,dt.
$$

Dla procesu stacjonarnego w szerokim sensie jej odpowiednikiem jest korelacja ensemble'owa $R_{xx}(\tau)=\mathbb{E}[X(t)X(t+\tau)]$. Utożsamienie średniej czasowej ze średnią statystyczną wymaga dodatkowego założenia ergodyczności. Dla sygnału rzeczywistego autokorelacja jest parzysta, a jej wartość w zerowym opóźnieniu odpowiada średniej mocy w przyjętym modelu.

**Korelacja wzajemna** porównuje dwa sygnały, gdy jeden z nich jest przesuwany względem drugiego:

$$
R_{xy}(\tau)=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}x(t+\tau)y(t)\,dt.
$$

W tej konwencji położenie maksimum wskazuje przesunięcie, dla którego przebiegi są najlepiej dopasowane.

**Przesunięte przebiegi:** krzywe $x(t)$ i $x(t+\tau)$ są przesunięte o $\tau$. Zmiana konwencji przesunięcia odwraca znak argumentu korelacji.

<svg viewBox="0 0 500 320" width="500" height="320" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <line x1="70" y1="260" x2="70" y2="30" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="70,25 66,35 74,35" fill="currentColor"/>
  <text x="80" y="38" font-size="14" fill="currentColor">X</text>
  <line x1="65" y1="215" x2="465" y2="215" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="470,215 460,211 460,219" fill="currentColor"/>
  <text x="465" y="232" font-size="14" fill="currentColor">t</text>
  <path d="M 95,190 C 115,150 130,115 142,115 C 155,115 168,265 186,265 C 202,265 212,240 225,245 C 238,250 245,235 262,200 C 278,170 295,185 315,185 C 335,185 352,150 368,165 C 382,178 395,182 412,175" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <text x="122" y="102" font-size="13" fill="currentColor">X(t+τ)</text>
  <path d="M 132,190 C 152,150 167,115 179,115 C 192,115 205,265 223,265 C 239,265 249,240 262,245 C 275,250 282,235 299,200 C 315,170 332,185 352,185 C 372,185 389,150 405,165 C 419,178 432,182 449,175" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <text x="166" y="102" font-size="13" fill="currentColor">X(t)</text>
  <line x1="179" y1="115" x2="179" y2="282" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="216" y1="255" x2="216" y2="282" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="179" y1="276" x2="216" y2="276" stroke="currentColor" stroke-width="1.1"/>
  <polygon points="179,276 184,274 184,278" fill="currentColor"/>
  <polygon points="216,276 211,274 211,278" fill="currentColor"/>
  <text x="195" y="293" font-size="13" fill="currentColor">τ</text>
</svg>

Dla procesu stacjonarnego w szerokim sensie, przy zgodności konwencji i warunkach istnienia transformat, twierdzenie Wienera–Chinchina łączy autokorelację z widmową gęstością mocy:

$$
S_x(\omega)=\int_{-\infty}^{\infty}R_{xx}(\tau)e^{-j\omega\tau}d\tau,
\qquad
R_{xx}(\tau)=\frac{1}{2\pi}\int_{-\infty}^{\infty}S_x(\omega)e^{j\omega\tau}d\omega.
$$

Autokorelacja opisuje zależność między chwilami, a $S_x(\omega)$ — rozkład mocy po pulsacjach.

## Sygnały losowe i rozkłady prawdopodobieństwa

<a id="prob-chapter"></a>

<a id="prob-1"></a>

### Zdarzenia i prawdopodobieństwo

Prawdopodobieństwo opisuje szansę zajścia zdarzenia i przyjmuje wartości od 0 do 1. Zdarzenie pewne ma prawdopodobieństwo 1, niemożliwe — 0.

Dla zdarzeń rozłącznych (nie mogą zajść jednocześnie):

$$
P(A\cup B)=P(A)+P(B).
$$

Dla zdarzeń niezależnych:

$$
P(A\cap B)=P(A)P(B).
$$

W ogólnym przypadku obowiązuje reguła mnożenia:

$$
P(A\cap B)=P(A)P(B\mid A)=P(B)P(A\mid B),
$$

gdzie $P(A\mid B)$ jest prawdopodobieństwem $A$ pod warunkiem, że zaszło $B$. Niezależność oznacza $P(A\mid B)=P(A)$, jeżeli $P(B)>0$.

<a id="prob-2"></a>

### Rozkłady dyskretne

Zmienna losowa dyskretna przyjmuje wartości z przeliczalnego zbioru. Rozkład przypisuje prawdopodobieństwo każdej wartości; suma prawdopodobieństw po całym zbiorze wynosi 1.

#### Rozkład dwumianowy

W każdej z $n$ niezależnych prób wynik jest sukcesem z prawdopodobieństwem $p$ albo porażką z prawdopodobieństwem $q=1-p$. Prawdopodobieństwo dokładnie $k$ sukcesów wynosi

$$
P(K=k)=\binom{n}{k}p^k(1-p)^{n-k},\qquad k=0,1,\ldots,n.
$$

Współczynnik $\binom{n}{k}=n!/[k!(n-k)!]$ liczy liczbę możliwych układów $k$ sukcesów. Wartość oczekiwana to $np$, a wariancja — $np(1-p)$.

#### Przybliżenie Poissona

Dla dużego $n$, małego $p$ i stałego $\lambda=np$ rozkład dwumianowy można przybliżyć rozkładem Poissona:

$$
P(K=k)\approx e^{-\lambda}\frac{\lambda^k}{k!},\qquad k=0,1,2,\ldots
$$

Parametr $\lambda$ jest oczekiwaną liczbą sukcesów/zdarzeń w rozważanym zbiorze prób.

#### Przybliżenie normalne rozkładu dwumianowego

Dla dostatecznie dużego $n$ zmienna $K$ ma przybliżony rozkład normalny o średniej $np$ i wariancji $np(1-p)$. Dla $x=k-np$ lokalne przybliżenie prawdopodobieństwa punktowego jest

$$
P(K=k)\approx\frac{1}{\sqrt{2\pi np(1-p)}}\exp\left(-\frac{x^2}{2np(1-p)}\right).
$$

Wartość po prawej jest gęstością normalną w punkcie $x$, używaną jako przybliżenie masy prawdopodobieństwa. Przy obliczaniu prawdopodobieństwa przedziału dla zmiennej dyskretnej można użyć korekty ciągłości. Krzywa przybliżenia jest symetryczna względem $x=0$.

**Schematyczny przebieg dyskretnego przybliżenia normalnego:** maksimum wypada w pobliżu średniej $np$, a prawdopodobieństwa maleją po obu stronach.

<svg viewBox="0 0 460 290" width="460" height="290" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <line x1="185" y1="265" x2="185" y2="25" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="185,20 181,30 189,30" fill="currentColor"/>
  <line x1="40" y1="220" x2="425" y2="220" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="430,220 420,216 420,224" fill="currentColor"/>
  <text x="415" y="238" font-size="13" fill="currentColor">x</text>
  <path d="M 85,220 C 125,215 155,105 185,105 C 215,105 245,215 285,220" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <text x="195" y="112" font-size="13" fill="currentColor">P(x)</text>
</svg>

<a id="prob-3"></a>

### Rozkłady ciągłe

Zmienna losowa ciągła może przyjmować dowolne wartości z przedziału. Opisuje ją **gęstość prawdopodobieństwa** $p_X(x)$. Prawdopodobieństwo znalezienia się w przedziale jest polem pod wykresem gęstości:

$$
P(a\le X\le b)=\int_a^b p_X(x)\,dx,
\qquad
\int_{-\infty}^{\infty}p_X(x)\,dx=1.
$$

Dla pojedynczego punktu $P(X=x)=0$; prawdopodobieństwa oblicza się dla przedziałów. Wykład ilustruje to rozkładem masy noworodków: zacieniowany obszar pod krzywą między 2 a 3 odpowiada $P(2\le G\le3)$, gdzie $G$ oznacza masę.

**Gęstość z zaznaczonym przedziałem:** pole pod krzywą między granicami jest prawdopodobieństwem, a całe pole pod gęstością wynosi 1.

<svg viewBox="0 0 500 320" width="500" height="320" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <line x1="115" y1="275" x2="115" y2="25" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="115,20 111,30 119,30" fill="currentColor"/>
  <text x="72" y="135" font-size="12" fill="currentColor" transform="rotate(-90 72 135)">Gęstość</text>
  <text x="90" y="145" font-size="12" fill="currentColor" transform="rotate(-90 90 145)">prawdopodobieństwa p(G)</text>
  <line x1="100" y1="240" x2="465" y2="240" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="470,240 460,236 460,244" fill="currentColor"/>
  <path d="M 195,240 L 195,180 C 215,165 230,130 245,120 L 245,240 Z" fill="currentColor" fill-opacity="0.22"/>
  <path d="M 115,240 C 145,235 172,198 195,180 C 215,165 230,130 245,120 C 260,108 275,108 290,122 C 315,148 340,215 390,240" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <line x1="195" y1="180" x2="195" y2="240" stroke="currentColor" stroke-width="1.2"/>
  <line x1="245" y1="120" x2="245" y2="240" stroke="currentColor" stroke-width="1.2"/>
  <line x1="155" y1="236" x2="155" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <text x="151" y="258" font-size="12" fill="currentColor">1</text>
  <line x1="195" y1="236" x2="195" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <text x="191" y="258" font-size="12" fill="currentColor">2</text>
  <line x1="245" y1="236" x2="245" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <text x="241" y="258" font-size="12" fill="currentColor">3</text>
  <line x1="285" y1="236" x2="285" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <text x="281" y="258" font-size="12" fill="currentColor">4</text>
  <line x1="325" y1="236" x2="325" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <text x="321" y="258" font-size="12" fill="currentColor">5</text>
  <line x1="390" y1="236" x2="390" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <text x="386" y="258" font-size="12" fill="currentColor">6</text>
  <text x="225" y="285" font-size="13" fill="currentColor">Waga noworodka G</text>
</svg>

Dystrybuanta opisuje prawdopodobieństwo, że zmienna nie przekroczy progu $x$:

$$
F_X(x)=P(X\le x)=\int_{-\infty}^{x}p_X(u)\,du.
$$

Dla rozkładu ciągłego $P(X<x)=P(X\le x)$.

<a id="prob-4"></a>

### Parametry rozkładu

Wartość oczekiwana (średnia) jest pierwszym momentem:

$$
\mu=E[X]=\int_{-\infty}^{\infty}x\,p_X(x)\,dx.
$$

Drugi moment względem zera (wartość średniokwadratowa) wynosi

$$
m_2=E[X^2]=\int_{-\infty}^{\infty}x^2p_X(x)\,dx.
$$

**Moda** jest wartością, dla której gęstość (lub masa) osiąga maksimum. **Mediana** dzieli całkowite prawdopodobieństwo na połowy. **Wariancja** mierzy rozrzut względem średniej:

$$
\sigma_X^2=E[(X-\mu)^2]
=\int_{-\infty}^{\infty}(x-\mu)^2p_X(x)\,dx
=E[X^2]-\mu^2.
$$

Odchylenie standardowe jest pierwiastkiem z wariancji: $\sigma_X=\sqrt{\sigma_X^2}$. Dla rozkładu symetrycznego i jednomodalnego średnia, mediana i moda są równe. Dla rozkładu skośnego na ogół się różnią; przykład wykładowy pokazuje ich oddzielne położenia.

<svg viewBox="0 0 500 320" width="500" height="320" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <line x1="125" y1="255" x2="125" y2="30" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="125,25 121,35 129,35" fill="currentColor"/>
  <text x="102" y="38" font-size="13" fill="currentColor">p(x)</text>
  <line x1="75" y1="215" x2="455" y2="215" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="460,215 450,211 450,219" fill="currentColor"/>
  <path d="M 95,210 C 125,195 170,180 205,165 C 240,145 268,100 295,100 C 318,100 335,155 348,215" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <line x1="256" y1="138" x2="256" y2="215" stroke="currentColor" stroke-width="1"/>
  <line x1="264" y1="130" x2="264" y2="215" stroke="currentColor" stroke-width="1"/>
  <line x1="295" y1="100" x2="295" y2="215" stroke="currentColor" stroke-width="1"/>
  <text x="251" y="232" font-size="12" fill="currentColor">x̄</text>
  <text x="255" y="256" font-size="12" fill="currentColor">x₁ mediana</text>
  <line x1="264" y1="242" x2="264" y2="220" stroke="currentColor" stroke-width="1"/>
  <polygon points="264,217 262,222 266,222" fill="currentColor"/>
  <text x="322" y="234" font-size="12" fill="currentColor">wartość modalna x₂</text>
</svg>

<a id="prob-5"></a>

### Rozkład normalny i zakłócenia

Rozkład normalny o średniej $\mu$ i odchyleniu standardowym $\sigma>0$ ma gęstość

$$
p_X(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right).
$$

Krzywa jest symetryczna względem $\mu$; większe $\sigma$ oznacza większy rozrzut. Pole pod krzywą w przedziale $[u_1,u_2]$ daje $P(u_1\le X\le u_2)$.

**Uzupełnienie — model zakłóceń:** wykład omawia rozkład normalny jako model napięcia zakłóceń. Przy średniej składowej stałej $\mu_U$:

$$
p_U(u)=\frac{1}{\sigma\sqrt{2\pi}}\exp\left(-\frac{(u-\mu_U)^2}{2\sigma^2}\right),
\qquad
P(u_1\le U\le u_2)=\int_{u_1}^{u_2}p_U(u)\,du.
$$

Jeżeli składowa stała została usunięta lub jest pomijalna, można przyjąć $\mu_U\approx0$. Wówczas rozkład jest skupiony wokół zera. Samo odjęcie składowej stałej nie gwarantuje jednak, że rzeczywiste zakłócenie ma rozkład normalny. Dla napięcia zakłóceń średnią można wyznaczać z długiej obserwacji albo z gęstości prawdopodobieństwa. W przypadku stacjonarnym i ergodycznym średnia czasowa realizacji odpowiada średniej statystycznej:

$$
\overline{u}=\lim_{T\to\infty}\frac{1}{T}\int_0^T u(t)\,dt
=E[U]=\int_{-\infty}^{\infty}u\,p_U(u)\,du.
$$

W skończonym czasie jest to estymacja i może różnić się od wartości oczekiwanej.

**Gęstość standardowego rozkładu normalnego:** krzywa jest rysunkiem funkcji o $\mu=0$ i $\sigma=1$; nie przedstawia danych pomiarowych.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Gęstość standardowego rozkładu normalnego"><title>Gęstość standardowego rozkładu normalnego</title><style>text{font:14px sans-serif;fill:currentColor}.axis{stroke:currentColor;stroke-width:1.5;fill:none}.curve{stroke:#2463a6;stroke-width:3;fill:none}.grid{stroke:#aaa;stroke-dasharray:4 5;opacity:.5}</style><line class="grid" x1="320" y1="45" x2="320" y2="260"/><path class="axis" d="M65 260H590 M320 275V35"/><path class="curve" d="M70.0 257.8 L78.3 257.1 L86.7 256.1 L95.0 254.9 L103.3 253.4 L111.7 251.4 L120.0 249.1 L128.3 246.2 L136.7 242.7 L145.0 238.5 L153.3 233.7 L161.7 228.0 L170.0 221.5 L178.3 214.1 L186.7 205.9 L195.0 196.8 L203.3 186.9 L211.7 176.4 L220.0 165.2 L228.3 153.7 L236.7 141.9 L245.0 130.2 L253.3 118.6 L261.7 107.6 L270.0 97.4 L278.3 88.2 L286.7 80.3 L295.0 73.9 L303.3 69.2 L311.7 66.3 L320.0 65.3 L328.3 66.3 L336.7 69.2 L345.0 73.9 L353.3 80.3 L361.7 88.2 L370.0 97.4 L378.3 107.6 L386.7 118.6 L395.0 130.2 L403.3 141.9 L411.7 153.7 L420.0 165.2 L428.3 176.4 L436.7 186.9 L445.0 196.8 L453.3 205.9 L461.7 214.1 L470.0 221.5 L478.3 228.0 L486.7 233.7 L495.0 238.5 L503.3 242.7 L511.7 246.2 L520.0 249.1 L528.3 251.4 L536.7 253.4 L545.0 254.9 L553.3 256.1 L561.7 257.1 L570.0 257.8"/><text x="585" y="282">x</text><text x="330" y="50">p(x)</text><text x="313" y="282">0</text><text x="158" y="282">−2</text><text x="478" y="282">2</text><text x="270" y="25">μ = 0, σ = 1</text></svg>

## Próbkowanie, aliasing i kwantowanie

<a id="sampling-chapter"></a>

<a id="sampling-1"></a>

### Próbkowanie

**Próbkowanie** zamienia sygnał ciągły w czasie na ciąg wartości zmierzonych w wybranych chwilach. Przy próbkowaniu równomiernym odstęp czasu jest stały:

$$
T_s=\frac{1}{f_s},\qquad x[n]=x_a(nT_s),\quad n\in\mathbb{Z},
$$

gdzie $T_s$ jest okresem próbkowania w sekundach, $f_s$ — częstotliwością próbkowania w hercach, a $x_a(t)$ — sygnałem analogowym. Wartość $x[n]$ jest liczbą, lecz przed kwantowaniem może być dowolną wartością z zakresu amplitud.

Przy próbkowaniu nierównomiernym chwile pobrania próbek nie są oddalone o stałe $T_s$. Transkrypcje wspominają o próbkowaniu równomiernym i nierównomiernym, ale nie podają szczegółowej metody rekonstrukcji dla tego drugiego przypadku. Zbyt długi okres próbkowania może pomijać istotne zmiany sygnału, natomiast bardzo krótki okres zwiększa liczbę próbek i obciążenie zapisu oraz dalszego przetwarzania. Dobór częstotliwości zależy od pasma sygnału i wymaganej dokładności.

**Przebieg ciągły i jego próbki:** punkty pokazują wartości sygnału w chwilach $nT_s$; ciąg próbek nie jest jeszcze schodkowym sygnałem kwantowanym.

<svg viewBox="0 0 540 430" width="540" height="430" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <line x1="100" y1="195" x2="100" y2="20" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="100,15 96,25 104,25" fill="currentColor"/>
  <text x="108" y="24" font-size="12" fill="currentColor">x(t)</text>
  <line x1="55" y1="165" x2="505" y2="165" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="510,165 500,161 500,169" fill="currentColor"/>
  <text x="502" y="182" font-size="12" fill="currentColor">t</text>
  <text x="90" y="180" font-size="12" fill="currentColor">0</text>
  <path d="M 65,78 C 82,86 92,92 100,96 C 115,104 128,118 145,118 C 165,118 195,82 225,82 C 252,82 275,118 298,118 C 312,118 320,104 335,104 C 355,104 395,126 445,146" fill="none" stroke="currentColor" stroke-width="1.7"/>
  <line x1="100" y1="415" x2="100" y2="225" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="100,220 96,230 104,230" fill="currentColor"/>
  <text x="108" y="229" font-size="12" fill="currentColor">x(nΔt)</text>
  <line x1="55" y1="385" x2="505" y2="385" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="510,385 500,381 500,389" fill="currentColor"/>
  <text x="502" y="402" font-size="12" fill="currentColor">n</text>
  <text x="90" y="400" font-size="12" fill="currentColor">0</text>
  <line x1="75" y1="385" x2="75" y2="298" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="75" cy="298" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="100" y1="385" x2="100" y2="316" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="100" cy="316" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="128" y1="385" x2="128" y2="332" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="128" cy="332" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="156" y1="385" x2="156" y2="336" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="156" cy="336" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="184" y1="385" x2="184" y2="316" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="184" cy="316" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="212" y1="385" x2="212" y2="298" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="212" cy="298" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="240" y1="385" x2="240" y2="286" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="240" cy="286" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="268" y1="385" x2="268" y2="284" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="268" cy="284" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="296" y1="385" x2="296" y2="298" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="296" cy="298" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="324" y1="385" x2="324" y2="316" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="324" cy="316" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="352" y1="385" x2="352" y2="320" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="352" cy="320" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="380" y1="385" x2="380" y2="316" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="380" cy="316" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="408" y1="385" x2="408" y2="326" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="408" cy="326" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="436" y1="385" x2="436" y2="342" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="436" cy="342" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <line x1="464" y1="385" x2="464" y2="355" stroke="currentColor" stroke-width="1" stroke-dasharray="4,3"/>
  <circle cx="464" cy="355" r="3.5" fill="none" stroke="currentColor" stroke-width="1.4"/>
</svg>

#### Próbkowanie jako mnożenie przez grzebień impulsów

Idealny model próbkowania można zapisać jako mnożenie sygnału przez okresowy ciąg impulsów Diraca:

$$
x_s(t)=x_a(t)\sum_{n=-\infty}^{\infty}\delta(t-nT_s)
=\sum_{n=-\infty}^{\infty}x_a(nT_s)\delta(t-nT_s).
$$

W dziedzinie częstotliwości powstają kopie widma sygnału, rozmieszczone co $f_s$. To właśnie odstęp między kopiami powoduje ograniczenie częstotliwości próbkowania.

<a id="sampling-2"></a>

### Twierdzenie o próbkowaniu i aliasing

Niech sygnał będzie ograniczony do częstotliwości $f_g$, tzn. jego widmo jest zerowe powyżej $f_g$. Idealne odtworzenie z równomiernych próbek jest możliwe, gdy częstotliwość próbkowania przekracza dwukrotność najwyższej częstotliwości:

$$
f_s>2f_g.
$$

Wartość graniczną $2f_g$ nazywa się częstotliwością Nyquista (lub tempem Nyquista dla danego pasma). Częstotliwość Nyquista przetwornika wynosi natomiast $f_N=f_s/2$. Te pojęcia są powiązane warunkiem granicznym, ale oznaczają różne wielkości. Przy dokładnej równości sygnał sinusoidalny o częstotliwości $f_s/2$ może zostać próbkowany zawsze w tych samych fazach, dlatego praktyczny układ stosuje zapas i filtr antyaliasingowy.

W rzeczywistych sygnałach widmo zwykle nie kończy się ostrą granicą. Wykład wprowadza więc praktyczną częstotliwość graniczną $f_g$: powyżej niej składowe są na tyle małe, że można je pominąć z określoną tolerancją. Przed próbkowaniem analogowy filtr dolnoprzepustowy ogranicza składowe, które po próbkowaniu mogłyby nałożyć się na pasmo użyteczne. Odcinek o skończonym czasie obserwacji także nie jest idealnie ograniczony widmowo; jego transformata stanowi przybliżenie, a okienkowanie może poszerzyć widmo.

> [!IMPORTANT]
> Warunek próbkowania dotyczy najwyższej istotnej częstotliwości sygnału i założenia o jego ograniczeniu pasmowym. Sama liczba próbek nie pozwala odzyskać składowych, które nakładają się po próbkowaniu.

#### Widmo próbkowanego sygnału

Kopie widma są oddalone o $f_s$. Gdy $f_s$ jest za małe, kopie zachodzą na siebie. Wówczas składowe wysokoczęstotliwościowe pojawiają się w próbkach jako pozorne składowe niższej częstotliwości — **aliasy**. Po takim nałożeniu nie da się jednoznacznie ustalić, która z oryginalnych składowych wytworzyła próbki.

**Powielone widma:** rozdzielone kopie odpowiadają próbkowaniu spełniającemu warunek; nakładające się kopie oznaczają aliasing.

<svg viewBox="0 0 640 360" width="640" height="360" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <defs>
    <pattern id="hatch" width="6" height="6" patternTransform="rotate(-45 0 0)" patternUnits="userSpaceOnUse">
      <line x1="0" y1="0" x2="0" y2="6" stroke="currentColor" stroke-width="0.9"/>
    </pattern>
  </defs>
  <!-- Wykres a) -->
  <text x="15" y="25" font-size="13" fill="currentColor">a)</text>
  <line x1="70" y1="150" x2="70" y2="30" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="70,25 66,33 74,33" fill="currentColor"/>
  <text x="38" y="38" font-size="11" fill="currentColor">|X(f)|</text>
  <line x1="35" y1="125" x2="285" y2="125" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="290,125 282,121 282,129" fill="currentColor"/>
  <text x="282" y="118" font-size="11" fill="currentColor">f</text>
  <polygon points="70,80 120,80 145,125 70,125" fill="url(#hatch)" stroke="currentColor" stroke-width="1.3"/>
  <text x="142" y="139" font-size="10" fill="currentColor">fₘₐₓ</text>
  <line x1="132" y1="98" x2="155" y2="70" stroke="currentColor" stroke-width="0.9"/>
  <text x="158" y="66" font-size="10" fill="currentColor">pasmo</text>
  <text x="158" y="77" font-size="10" fill="currentColor">podstawowe</text>
  <!-- Wykres b) -->
  <text x="330" y="38" font-size="13" fill="currentColor">b)</text>
  <line x1="395" y1="165" x2="395" y2="55" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="395,50 391,58 399,58" fill="currentColor"/>
  <text x="360" y="65" font-size="11" fill="currentColor">|Xₛ(f)|</text>
  <line x1="360" y1="145" x2="625" y2="145" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="630,145 622,141 622,149" fill="currentColor"/>
  <text x="622" y="138" font-size="11" fill="currentColor">f</text>
  <polygon points="395,105 440,105 462,145 395,145" fill="url(#hatch)" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="442,145 464,105 512,105 534,145" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="514,145 536,105 584,105 606,145" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="442,145 452,126 462,145" fill="currentColor" fill-opacity="0.45"/>
  <text x="444" y="157" font-size="9" fill="currentColor">Obszar</text>
  <text x="440" y="167" font-size="9" fill="currentColor">aliasingu</text>
  <text x="485" y="157" font-size="10" fill="currentColor">fₛ</text>
  <text x="556" y="157" font-size="10" fill="currentColor">2fₛ</text>
  <!-- Wykres c) -->
  <text x="15" y="205" font-size="13" fill="currentColor">c)</text>
  <line x1="70" y1="335" x2="70" y2="215" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="70,210 66,218 74,218" fill="currentColor"/>
  <text x="35" y="226" font-size="11" fill="currentColor">|Xₛ(f)|</text>
  <line x1="35" y1="310" x2="305" y2="310" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="310,310 302,306 302,314" fill="currentColor"/>
  <text x="302" y="303" font-size="11" fill="currentColor">f</text>
  <polygon points="70,270 115,270 137,310 70,310" fill="url(#hatch)" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="155,310 177,270 227,270 249,310" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <polyline points="267,310 289,270 302,270" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <text x="199" y="323" font-size="10" fill="currentColor">fₛ</text>
</svg>

#### Dwa sygnały zgodne z tymi samymi próbkami

Próbki mogą leżeć jednocześnie na przebiegu sinusoidy wolnej i szybkiej. Ciąg wartości dyskretnych sam w sobie nie rozstrzyga, który sygnał ciągły go wygenerował; bez dodatkowej informacji istnieje wiele zgodnych przebiegów. To graficzna interpretacja aliasingu i utraty jednoznaczności rekonstrukcji.

<svg viewBox="0 0 600 380" width="600" height="380" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <!-- Oś pionowa: amplituda -->
  <line x1="90" y1="335" x2="90" y2="25" stroke="currentColor" stroke-width="1.4"/>
  <polygon points="90,20 86,28 94,28" fill="currentColor"/>
  <text x="42" y="185" font-size="13" fill="currentColor" transform="rotate(-90 42 185)">amplituda</text>
  <!-- Podziałki osi pionowej (-1 do 1 co 0.2) -->
  <line x1="86" y1="50" x2="94" y2="50" stroke="currentColor" stroke-width="1"/>
  <text x="72" y="54" font-size="10" fill="currentColor">1</text>
  <line x1="86" y1="76" x2="94" y2="76" stroke="currentColor" stroke-width="1"/>
  <text x="64" y="80" font-size="10" fill="currentColor">0,8</text>
  <line x1="86" y1="102" x2="94" y2="102" stroke="currentColor" stroke-width="1"/>
  <text x="64" y="106" font-size="10" fill="currentColor">0,6</text>
  <line x1="86" y1="128" x2="94" y2="128" stroke="currentColor" stroke-width="1"/>
  <text x="64" y="132" font-size="10" fill="currentColor">0,4</text>
  <line x1="86" y1="154" x2="94" y2="154" stroke="currentColor" stroke-width="1"/>
  <text x="64" y="158" font-size="10" fill="currentColor">0,2</text>
  <line x1="86" y1="180" x2="94" y2="180" stroke="currentColor" stroke-width="1"/>
  <text x="72" y="184" font-size="10" fill="currentColor">0</text>
  <line x1="86" y1="206" x2="94" y2="206" stroke="currentColor" stroke-width="1"/>
  <text x="60" y="210" font-size="10" fill="currentColor">-0,2</text>
  <line x1="86" y1="232" x2="94" y2="232" stroke="currentColor" stroke-width="1"/>
  <text x="60" y="236" font-size="10" fill="currentColor">-0,4</text>
  <line x1="86" y1="258" x2="94" y2="258" stroke="currentColor" stroke-width="1"/>
  <text x="60" y="262" font-size="10" fill="currentColor">-0,6</text>
  <line x1="86" y1="284" x2="94" y2="284" stroke="currentColor" stroke-width="1"/>
  <text x="60" y="288" font-size="10" fill="currentColor">-0,8</text>
  <line x1="86" y1="310" x2="94" y2="310" stroke="currentColor" stroke-width="1"/>
  <text x="68" y="314" font-size="10" fill="currentColor">-1</text>
  <!-- Oś pozioma: czas -->
  <line x1="80" y1="325" x2="555" y2="325" stroke="currentColor" stroke-width="1.4"/>
  <polygon points="560,325 552,321 552,329" fill="currentColor"/>
  <text x="315" y="350" font-size="13" fill="currentColor">czas</text>
  <!-- Sygnał wysokiej częstotliwości (ok. 6.75 okresu: y = 180 - 130 * sin(2*pi*f*t)) -->
  <path d="M 90,180 C 97,95 102,50 106,50 C 110,50 115,95 122,180 C 129,265 134,310 138,310 C 142,310 147,265 154,180 C 161,95 166,50 170,50 C 174,50 179,95 186,180 C 193,265 198,310 202,310 C 206,310 211,265 218,180 C 225,95 230,50 234,50 C 238,50 243,95 250,180 C 257,265 262,310 266,310 C 270,310 275,265 282,180 C 289,95 294,50 298,50 C 302,50 307,95 314,180 C 321,265 326,310 330,310 C 334,310 339,265 346,180 C 353,95 358,50 362,50 C 366,50 371,95 378,180 C 385,265 390,310 394,310 C 398,310 403,265 410,180 C 417,95 422,50 426,50 C 430,50 435,95 442,180 C 449,265 454,310 458,310 C 462,310 467,265 474,180 C 481,95 486,50 490,50 C 494,50 499,95 506,180 C 513,265 518,310 522,310" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <!-- Sygnał aliasowany (niskiej częstotliwości, przechodzący przez próbki) -->
  <path d="M 90,180 C 135,95 168,50 198,50 C 228,50 261,95 306,180 C 351,265 384,310 414,310 C 444,310 477,265 522,180" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <!-- Punkty próbek na przecięciu obu przebiegów -->
  <circle cx="90" cy="180" r="2.5" fill="currentColor"/>
  <circle cx="162" cy="70" r="2.5" fill="currentColor"/>
  <circle cx="234" cy="70" r="2.5" fill="currentColor"/>
  <circle cx="306" cy="180" r="2.5" fill="currentColor"/>
  <circle cx="378" cy="290" r="2.5" fill="currentColor"/>
  <circle cx="450" cy="290" r="2.5" fill="currentColor"/>
  <circle cx="522" cy="180" r="2.5" fill="currentColor"/>
</svg>



Dla czasu obserwacji znacznie dłuższego niż okres graniczny, $T\gg1/(2f_g)$, i równomiernego próbkowania na granicy Nyquista liczba próbek wynosi w przybliżeniu $N\approx2f_gT$, a odstęp próbek $\Delta t\approx1/(2f_g)$. Są to oszacowania dla warunku granicznego, a nie ogólne równania rekonstrukcji.

<a id="sampling-3"></a>

### Kwantowanie i kodowanie

**Kwantowanie** przypisuje próbce amplitudy jedną z dozwolonych wartości. Dla kwantyzatora równomiernego poziomy są oddalone o stały krok $q$. Przy przypisaniu do najbliższego poziomu, z konwencją progów zgodną z funkcją podłogi:

$$
x_q=q\left\lfloor\frac{x}{q}+\frac{1}{2}\right\rfloor,
\qquad e_q=x_q-x.
$$

Dla próbek wewnątrz zakresu pracy, bez przeciążenia, błąd spełnia $|e_q|\le q/2$. Konwencja znaku błędu może być odwrócona; tutaj błąd zdefiniowano jako wartość po kwantowaniu minus wartość wejściowa. Wykres charakterystyki pokazuje schodkowe poziomy wyjściowe, a przebieg błędu piłokształtne odcinki między kolejnymi progami.

**Charakterystyka kwantyzatora:** poziomy wyjściowe są skwantowane; idealne odwzorowanie liniowe jest pokazane jako odniesienie.

<svg viewBox="0 0 520 340" width="520" height="340" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <line x1="250" y1="320" x2="250" y2="20" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="250,15 246,25 254,25" fill="currentColor"/>
  <text x="258" y="25" font-size="12" fill="currentColor">X*, X</text>
  <line x1="40" y1="175" x2="495" y2="175" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="500,175 490,171 490,179" fill="currentColor"/>
  <text x="492" y="192" font-size="12" fill="currentColor">X</text>
  <text x="239" y="189" font-size="12" fill="currentColor">0</text>
  <line x1="75" y1="305" x2="435" y2="45" stroke="currentColor" stroke-width="1.6"/>
  <line x1="250" y1="175" x2="385" y2="77" stroke="currentColor" stroke-width="1.1" stroke-dasharray="4,3"/>
  <line x1="250" y1="175" x2="115" y2="273" stroke="currentColor" stroke-width="1.1" stroke-dasharray="4,3"/>
  <line x1="55" y1="286" x2="115" y2="286" stroke="currentColor" stroke-width="1.6"/>
  <line x1="115" y1="286" x2="115" y2="258" stroke="currentColor" stroke-width="1.6"/>
  <line x1="115" y1="258" x2="155" y2="258" stroke="currentColor" stroke-width="1.6"/>
  <line x1="155" y1="258" x2="155" y2="225" stroke="currentColor" stroke-width="1.6"/>
  <line x1="155" y1="225" x2="250" y2="225" stroke="currentColor" stroke-width="1.6"/>
  <line x1="250" y1="125" x2="345" y2="125" stroke="currentColor" stroke-width="1.6"/>
  <line x1="345" y1="125" x2="345" y2="92" stroke="currentColor" stroke-width="1.6"/>
  <line x1="345" y1="92" x2="385" y2="92" stroke="currentColor" stroke-width="1.6"/>
  <line x1="385" y1="92" x2="385" y2="64" stroke="currentColor" stroke-width="1.6"/>
  <line x1="385" y1="64" x2="455" y2="64" stroke="currentColor" stroke-width="1.6"/>
  <line x1="115" y1="175" x2="115" y2="286" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="155" y1="175" x2="155" y2="258" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="345" y1="125" x2="345" y2="175" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="385" y1="64" x2="385" y2="175" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="115" y1="286" x2="250" y2="286" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="155" y1="258" x2="250" y2="258" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="250" y1="225" x2="345" y2="225" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="250" y1="125" x2="345" y2="125" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="250" y1="92" x2="345" y2="92" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <line x1="250" y1="64" x2="385" y2="64" stroke="currentColor" stroke-width="0.9" stroke-dasharray="3,2"/>
  <text x="108" y="168" font-size="11" fill="currentColor">X₁</text>
  <text x="148" y="168" font-size="11" fill="currentColor">X₂</text>
  <text x="378" y="190" font-size="11" fill="currentColor">X₀</text>
  <text x="223" y="290" font-size="11" fill="currentColor">X*₀</text>
  <text x="223" y="262" font-size="11" fill="currentColor">X*₁</text>
  <text x="223" y="229" font-size="11" fill="currentColor">X*₂</text>
  <text x="214" y="96" font-size="11" fill="currentColor">X*ₙ₋₁</text>
  <text x="222" y="68" font-size="11" fill="currentColor">X*ₙ</text>
</svg>

**Kwantyzator równomierny i jego błąd:** górny wykres przedstawia schodkowe wyjście, dolny — błąd kwantowania.

<svg viewBox="0 0 640 360" width="640" height="360" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;">
  <!-- Charakterystyka statyczna kwantyzatora równomiernego -->
  <line x1="150" y1="265" x2="150" y2="20" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="150,15 146,23 154,23" fill="currentColor"/>
  <text x="132" y="25" font-size="11" fill="currentColor">X_q</text>
  <line x1="35" y1="150" x2="275" y2="150" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="280,150 272,146 272,154" fill="currentColor"/>
  <text x="270" y="165" font-size="11" fill="currentColor">x</text>
  <!-- Podziałki X -->
  <line x1="75" y1="147" x2="75" y2="153" stroke="currentColor" stroke-width="1"/>
  <line x1="100" y1="147" x2="100" y2="153" stroke="currentColor" stroke-width="1"/>
  <line x1="125" y1="147" x2="125" y2="153" stroke="currentColor" stroke-width="1"/>
  <line x1="175" y1="147" x2="175" y2="153" stroke="currentColor" stroke-width="1"/>
  <text x="167" y="164" font-size="9" fill="currentColor">q/2</text>
  <line x1="200" y1="147" x2="200" y2="153" stroke="currentColor" stroke-width="1"/>
  <line x1="225" y1="147" x2="225" y2="153" stroke="currentColor" stroke-width="1"/>
  <line x1="250" y1="147" x2="250" y2="153" stroke="currentColor" stroke-width="1"/>
  <!-- Podziałki Y -->
  <line x1="147" y1="115" x2="153" y2="115" stroke="currentColor" stroke-width="1"/>
  <text x="136" y="118" font-size="9" fill="currentColor">q</text>
  <line x1="147" y1="80" x2="153" y2="80" stroke="currentColor" stroke-width="1"/>
  <text x="131" y="83" font-size="9" fill="currentColor">2q</text>
  <line x1="147" y1="45" x2="153" y2="45" stroke="currentColor" stroke-width="1"/>
  <text x="131" y="48" font-size="9" fill="currentColor">3q</text>
  <line x1="147" y1="185" x2="153" y2="185" stroke="currentColor" stroke-width="1"/>
  <line x1="147" y1="220" x2="153" y2="220" stroke="currentColor" stroke-width="1"/>
  <!-- Schodki kwantyzatora -->
  <polyline points="75,220 100,220 100,185 125,185 125,150 175,150 175,115 200,115 200,80 225,80 225,45 250,45" fill="none" stroke="currentColor" stroke-width="1.5"/>

<!-- Charakterystyka błędu wnoszonego podczas kwantyzacji -->

<line x1="465" y1="335" x2="465" y2="185" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="465,180 461,188 469,188" fill="currentColor"/>
  <text x="450" y="192" font-size="11" fill="currentColor">ε</text>
  <text x="470" y="238" font-size="9" fill="currentColor">+q/2</text>
  <line x1="335" y1="260" x2="615" y2="260" stroke="currentColor" stroke-width="1.3"/>
  <polygon points="620,260 612,256 612,264" fill="currentColor"/>
  <text x="610" y="274" font-size="11" fill="currentColor">x</text>
  <!-- Przebieg piłokształtny błędu -->
  <polyline points="355,235 355,285 395,235 395,285 435,235 435,285 485,235 485,285 525,235 525,285 565,235 565,285 605,235" fill="none" stroke="currentColor" stroke-width="1.4"/>
</svg>

Rzeczywisty przetwornik ma skończoną liczbę poziomów. Poza zakresem wejściowym występuje przeciążenie lub nasycenie; wtedy ograniczenie $|e_q|\le q/2$ nie obowiązuje. Dla idealnego, równomiernego kwantyzatora i błędu modelowanego jako jednostajny, nieskorelowany z sygnałem na przedziale $[-q/2,q/2]$, wariancja błędu wynosi

$$
\sigma_e^2=\frac{q^2}{12}.
$$

To przybliżenie modelowe; nie jest prawem dla każdego sygnału ani małej liczby poziomów.

Po kwantowaniu następuje **kodowanie**: każdemu poziomowi przypisuje się słowo cyfrowe. Przy $b$ bitach można zakodować najwyżej $2^b$ poziomów. Próbkowanie wybiera chwile pomiaru, kwantowanie ogranicza możliwe amplitudy, a kodowanie przedstawia wybrany poziom jako ciąg bitów.

Kwantyzator **nierównomierny** ma poziomy rozmieszczone z różnymi odstępami. Transkrypcje wskazują ten rodzaj, lecz nie dostarczają wystarczających danych do odtworzenia konkretnej charakterystyki ani prawa kompresji.

<a id="sampling-4"></a>

### Praktyczny tor analogowo-cyfrowy

```mermaid
flowchart LR
    A["Sygnał analogowy"] --> B["Filtr antyaliasingowy"]
    B --> C["Próbkowanie"]
    C --> D["Kwantowanie amplitudy"]
    D --> E["Kodowanie poziomu"]
    E --> F["Ciąg próbek cyfrowych"]
```

Filtr ogranicza pasmo przed pobraniem próbek. Próbkowanie zapisuje wartości w wybranych chwilach, kwantowanie przypisuje im poziomy, a kodowanie tworzy reprezentację bitową. Błąd kwantowania można ograniczyć mniejszym krokiem (większą liczbą poziomów), zaś aliasing — odpowiednim ograniczeniem pasma i doborem $f_s$.

<a id="doprecyzowania"></a>

## Doprecyzowania do wzorów i założeń

Wartość średnia sygnału jest średnią z $x(t)$, natomiast średnia moc wynika ze średniej z $|x(t)|^2$. Dla autokorelacji czasowej uśrednianie po skończonym oknie zapisuje się na przedziale $[-T,T]$ z dzielnikiem $2T$. Dystrybuanta spełnia $F_X(x)=P(X\le x)$ i dla zmiennej ciągłej jest całką z gęstości od $-\infty$ do $x$.

Widmo sygnału ciągłego aperiodycznego nie jest z zasady okresowe; okresowość widma względem częstotliwości dotyczy dyskretnego czasu. Przybliżenie normalne rozkładu dwumianowego jest przybliżeniem masy punktowej, a nie utożsamieniem masy dyskretnej z gęstością. Skończone okno obserwacji poszerza widmo, dlatego praktyczna granica pasma $f_g$ oznacza próg istotności składowych.

Warunek próbkowania zakłada pasmo ograniczone do $f_g$; w praktycznym torze stosuje się filtr antyaliasingowy i zapas częstotliwości próbkowania. Wariancja błędu kwantowania $q^2/12$ dotyczy idealnego modelu jednostajnego błędu bez przeciążenia i przy założeniu nieskorelowania błędu z sygnałem.

<a id="zakres-zrodel"></a>

## Źródła

### Notatki użytkownika

- `Wykład/CMAiPS_Wyk_Hotes.md` — aktualne notatki w Markdown.
- `Wykład/CMAiPS_Wyk.xopp` oraz `Wykład/CMAiPS_Wyk_annotated.pdf` — notatnik Xournal++ i jego 13-stronicowy eksport PDF.
- `Wykład/ai/v1/`, `Wykład/ai/v2/`, `Wykład/ai/ocr_note/` — starsze warianty notatek użytkownika oraz powiązane teksty wzorów i wykresów; uwzględniono je po porównaniu z aktualnymi materiałami.

### Materiały wykładowe i wykresy

- `Wykład/Wzory_full.md` — źródłowy zapis wzorów i wykresów; wszystkie dziewięć unikalnych wykresów SVG zachowano w dokumencie.
- Zdjęcia i slajdy: `Wykład/avif/`, `Wykład/zdj0/`, `Wykład/zdj5/`, `Wykład/zdj6/`; zdjęcie dwóch sinusoid zgodnych z tymi samymi próbkami znajduje się także w `GRAFIKI/aliasing_same_samples.jpg`.
- Sylabus: `DOC/B2-06-01_Cyfrowe_metody_analizy_i_przetwarzania_sygnalow_ST.pdf`.

### Transkrypcje wykładów

Uwzględniono treść merytoryczną wszystkich 22 plików TXT/SRT z `Wykład/srt/`. Powtórzone warianty scalono, a zniekształcenia automatycznego rozpoznawania mowy zweryfikowano z pozostałymi źródłami.

- `CMAiPS.txt`, `CMAiPS.srt`, `CMAiPS_cp.txt`, `CMAiPS_cp.srt`.
- `CMAiPS2.txt`, `CMAiPS2.srt`, `CMAiPS2_cp.txt`, `CMAiPS2_cp.srt`.
- `CMAiPS3.txt`, `CMAiPS3.srt`, `CMAiPS3_cp.txt`, `CMAiPS3_cp.srt`.
- `CMAiPS_t2.txt`, `CMAiPS_t2.srt`.
- `sig2.txt`, `sig2.srt`, `sig2_cp.txt`, `sig2_cp.srt`.
- `syg3.txt`, `syg3.srt`, `syg3_cp.txt`, `syg3_cp.srt`.

### Źródła uzupełniające do weryfikacji

- [MIT — Sampling and Aliasing](https://sigproc.mit.edu/_static/spring26/recitations/Sampling_and_Aliasing.pdf).
- [UCSB — Uniform Quantizer](https://web.ece.ucsb.edu/~manj/ece178W04/e178-04L6.pdf).
