# Brief: optymalizacja planu jedzenia — Hanoi + Ninh Bình, 29.08–03.09.2026

## 0. Jak uruchomić

1. Zapisz ten plik jako `hanoi-food/brief.md` w folderze roboczym.
2. Uruchom Claude Code w tym folderze, najlepiej w auto mode (goal nie zmienia trybu uprawnień — bez auto mode Claude będzie pytał o zgodę na każde wyszukiwanie).
3. Wklej komendę z sekcji 9 (`/goal …`). Nic więcej nie trzeba pisać — ustawienie celu od razu startuje pracę.
4. Wynik: `hanoi-food/plan.md` i `hanoi-food/weryfikacja.md`. Postęp widać po `/goal` bez argumentów; przerwanie: `/goal clear`.

Ewaluator celu widzi tylko transkrypt (nie czyta plików sam) — dlatego warunek 9 w komendzie każe wypisać tabelę końcową na ekran.

## 1. Kontekst (stałe)

- Kto: Marcin + Nga. Nga mówi po wietnamsku — brak angielskiego menu nie jest problemem, lokale „tylko dla miejscowych" są w porządku.
- Hotel: Parklane Central Hanoi, 4 Tô Tịch, Hoàn Kiếm (21.0318, 105.8495). Bez śniadań hotelowych.
- Cel kulinarny: kuchnia północnego Wietnamu (Hanoi + Ninh Bình). Liczy się stosunek jakości do ceny; unikać lokali z zawyżonymi cenami „dla turystów".
- Płatność: gotówka w małych lokalach; karta tylko w dużych restauracjach (doliczają VAT).
- 01–02.09 = Quốc khánh (święto narodowe). Część rodzinnych lokali może być zamknięta. 02.09 wieczorem zamknięte ulice wokół Hoàn Kiếm, fajerwerki 21:00–21:15 (stanowiska: 44 Lê Thái Tổ i Bưu điện Hà Nội).
- Sobota 29.08 od 19:00 i niedziela 30.08: strefa piesza wokół Hoàn Kiếm.
- Pogoda: deszcz od popołudnia 29.08 do 01.09, 02.09 poprawa.

## 2. Harmonogram i sloty

13 slotów obowiązkowych (S1–S13) i 3 opcjonalne (O1–O3). Kotwica = miejsce, w którym Marcin i Nga są tuż przed slotem / tuż po nim.

| # | Data | Okno | Kotwica | Uwagi |
|---|---|---|---|---|
| S1 | 29.08 sob | 10:00–10:45 | hotel (bag drop 10:00, pokój od 14:00) | phở; potem spacer nad Hoàn Kiếm / Đền Ngọc Sơn |
| S2 | 29.08 sob | 10:45–11:30 | między S1 a Đền Ngọc Sơn | kawa jajeczna (cà phê trứng) |
| S3 | 29.08 sob | 12:30–13:30 | Stare Miasto, powrót do hotelu na check-in 14:00 | lekki lunch (po phở o 10:15) |
| S4 | 29.08 sob | 18:00–19:15 | start: Train Street (kawiarnie z pozwoleniem przy Phùng Hưng / Trần Phú) → koniec: teatr Thăng Long, 57 Đinh Tiên Hoàng, odbiór biletów 19:30, spektakl 20:00 | lokal na trasie lub blisko niej |
| O1 | 29.08 sob | 21:00–23:00 | Tạ Hiện | po spektaklu, opcjonalny |
| S5 | 30.08 ndz | 05:45–06:25 | hotel; 06:30 Grab pod Mauzoleum HCM (kolejka 06:45) | śniadanie musi się zmieścić w 40 min |
| S6 | 30.08 ndz | 11:30–13:00 | po Cytadeli Thăng Long (19C Hoàng Diệu), przed Văn Miếu (58 Quốc Tử Giám); potem Hỏa Lò | lunch |
| S7 | 30.08 ndz | 16:00–17:30 | pagoda Trấn Quốc (Thanh Niên) | przekąska, nie pełny posiłek |
| S8 | 30.08 ndz | 18:30–20:30 | hotel / Stare Miasto | kolacja; danie ustalone: chả cá |
| S9 | 31.08 pon | 06:45–07:30 | sedan z Hanoi (wyjazd 05:50) → Hang Múa 07:45 | śniadanie z postoju na trasie kierowcy, najlepiej miasto Ninh Bình |
| S10 | 31.08 pon | 12:30–14:00 | przystań Tràng An (20.2567, 105.9163); ~14:30 wyjazd do Hanoi | lunch; danie ustalone: dê núi + cơm cháy |
| S11 | 31.08 pon | 17:30–19:30 | hotel (powrót 16:30–17:30) | kolacja, po długim dniu — blisko |
| S12 | 01.09 wt | 07:00–07:50 | hotel; bagaż do przechowalni 07:00, lobby 08:00, van Peony 08:10–08:35 | śniadanie. Lunch i kolacja 01.09 oraz śniadanie i lunch 02.09 — na statku, nie planować |
| S13 | 02.09 śr | 17:15–19:15 | hotel (check-in 15:00–16:00); wyjście nad jezioro 19:30–20:00 | kolacja; poza ścisłą strefą zamknięć albo w zasięgu pieszym; święto |
| O2 | 02.09 śr | 22:00–23:00 | wschodni brzeg jeziora → hotel | po fajerwerkach, opcjonalny |
| O3 | 03.09 czw | 05:15 | wyjazd 05:30 na Nội Bài T1 (odprawa przy stanowisku Pacific Airlines, lot 08:15) | realnie tylko lotnisko lub sklep 24h; opcjonalny |

## 3. Baseline — propozycja do optymalizacji

Źródło: Claude (claude.ai), 29.08.2026, oceny i godziny z Google Places z tego dnia. Dystanse pieszo od kotwicy.

| Slot | A | B |
|---|---|---|
| S1 | Phở 10 Lý Quốc Sư, 10 Lý Quốc Sư — 160 m; 6:00–22:00; 4,1 (12 tys. opinii); Michelin; ~75 tys. | Phở Sướng, 24B ngõ Trung Yên — 330 m; sob 5:00–12:00 i 17:00–21:30; 4,4 (2,4 tys.); ~55 tys. |
| S2 | Café Giảng, 39 Nguyễn Hữu Huân — 7:00–22:30; 4,4 (16,8 tys.); ~35 tys. | Cafe Đinh, 13 Đinh Tiên Hoàng, II piętro — 7:00–22:00; 4,6 (4,8 tys.) |
| S3 | Bún đậu mắm tôm Cô Hoa, 25 Ấu Triệu — 420 m; 6:30–22:00; 4,4 (324); ~50 tys. | Bún ốc cô Huệ (Aunt Hue's), 43 Nguyễn Siêu — 520 m; 6:00–15:00; 4,5 (232); ~40 tys. |
| S4 | Miến lươn Đông Thịnh, 87 Hàng Điếu — 6:30–22:00; 4,1 (1,3 tys.); Michelin Bib Gourmand; ~60 tys.; 700 m do teatru | Bánh cuốn Thanh Vân, 14 Hàng Gà — 7:00–13:30 i 17:00–21:00; ~45 tys.; 850 m do teatru |
| O1 | Tạ Hiện (bia hơi); Xôi Yến, 35B Nguyễn Hữu Huân — 6:00–24:00; 4,0 (4,5 tys.) | — |
| S5 | Phở Sướng — niedziela od 5:00 | Phở Gia Truyền Bát Đàn, 49 Bát Đàn — 370 m; 6:00–11:00 i 17:00–21:30; 4,3 (5,6 tys.); ~60 tys. |
| S6 | Bún chả Hương Liên, 24 Lê Văn Hưu — 8:00–20:00; 4,1 (12,3 tys.); ~50 tys., zestaw ~110 tys.; objazd ~2,5 km w każdą stronę | Bún chả Sinh Từ, 57A Nguyễn Khuyến — 350 m od Văn Miếu; 7:00–20:00; 3,6 (397); ~50 tys. |
| S7 | Phở cuốn Hưng Bền, 118 Trấn Vũ — 600 m od Trấn Quốc; 9:00–23:00; 4,4 (1,2 tys.); ~80 tys./10 rolek | inne phở cuốn na Ngũ Xã (150 m dalej) — bez konkretnego lokalu, NIEZWERYFIKOWANE |
| S8 | Chả Cá Thăng Long, 17A Chả Cá — 420 m; 9:00–23:00; 4,7 (581); ~170 tys./porcja | Chả Cá Lăng Ngon 3B, 115B Phùng Hưng — 530 m; 9:30–14:00 i 17:00–22:30; 4,7 (212); ~155 tys. |
| S9 | Miến lươn Bà Phấn, 995 Trần Hưng Đạo, Ninh Bình — 5:00–20:30; 4,3 (233); 60–80 tys. | Phở bò gia truyền Nam Định Đại Quán, 362 Trần Hưng Đạo, Ninh Bình — 6:30–22:00; 4,2 (107) |
| S10 | Dũng Phố Núi, Hoa Lư — ~1 km od przystani Tràng An; 7:00–23:00; 4,4 (2,6 tys.); ~400 tys. na dwoje | Nhà hàng Đức Dẫn, koło Tam Cốc — ~12 min jazdy; 6:00–23:30; 4,8 (576) |
| S11 | Phở Gà Nguyệt, 5B Phủ Doãn — 270 m; 6:30–24:00; 4,4 (3,4 tys.); Michelin; ~65 tys.; phở trộn gà | Bún riêu Cô Hoàn, 47 Hàng Lược — 650 m; 6:00–13:30 i 17:00–21:00; 4,2 (94); ~40 tys. |
| S12 | Bánh cuốn Thanh Vân, 14 Hàng Gà — od 7:00 | Phở Bát Đàn — od 6:00 |
| S13 | Quán Ăn Ngon, 18 Phan Bội Châu — 900 m; 6:30–22:00; 4,4 (5,8 tys.); ~200 tys./os.; karta = +VAT | Bún chả 74 Hàng Quạt — 100 m; 9:30–21:00; 4,3 (722); ~50 tys.; fallback świąteczny: Ngon Garden, 70 Nguyễn Du — 4,1 (2,3 tys.) |
| O2 | Xôi Yến lub Phở Gà Nguyệt — oba do 24:00 | — |
| O3 | sklep 24h (bánh mì + kawa) | Big Bowl na lotnisku — potwierdzony tylko w T2 (24h, 2,8), T1 NIEZWERYFIKOWANY |

## 4. Odrzucone — nie proponuj ponownie

- Bún Thang Bà Đức, 48 Cầu Gỗ — 1,8, opinie o naciąganiu.
- Bún thang Bà Ẩm, 37 Cửa Nam — 3,7, „zawyżone ceny, wodnisty rosół".
- Bánh Tôm Hồ Tây, Thanh Niên — 2,3.
- Bún Ngan Nhàn, 11 ngõ Trung Yên — 3,9, przymus zamawiania napojów.
- Nhà hàng Dê Chính Thư, Ninh Bình — opinie o brudzie i „tourist trap".
- Chả Cá Lã Vọng, 14 Chả Cá — brak potwierdzenia, że działa; nie proponować bez źródła z ostatnich 3 miesięcy.
- Bún đậu Hương, 55 ngõ Phất Lộc — zamknięte.

## 5. Kryteria optymalizacji — twarde progi

1. Godziny: A i B otwarte przez całe okno slotu w danym dniu tygodnia. Dla S12 i S13 (święto) sprawdź informację o pracy 01–02.09 (fanpage, posty z Quốc khánh 2025, „nghỉ lễ 2/9"); brak informacji = jawna adnotacja i B musi być dużym lokalem pracującym codziennie.
2. Ocena: Google ≥ 4,0 przy ≥ 100 opiniach albo TripAdvisor ≥ 4,0 przy ≥ 50. Wyjątek tylko z jednozdaniowym uzasadnieniem.
3. Dystans: Hanoi — A ≤ 600 m pieszo od kotwicy, B ≤ 600 m od A. S4 — A i B na trasie Train Street → teatr lub ≤ 400 m od niej. S9 — na faktycznej trasie kierowcy (CT01 → Hang Múa). S10 — ≤ 15 min jazdy od przystani Tràng An.
4. Cena na osobę: zupy / bún / bánh cuốn / xôi ≤ 90 tys.; kawa jajeczna ≤ 50 tys.; chả cá ≤ 200 tys.; koza w Ninh Bình ≤ 500 tys. na dwoje z ryżem i cơm cháy; S13 (restauracja) ≤ 250 tys. Opinie o dopłatach za niezamawiane dodatki lub dwóch cennikach = odrzuć.
5. Pokrycie kuchni — w opcjach A muszą wystąpić: phở bò, phở gà, bún chả, chả cá, bún đậu mắm tôm, bánh cuốn, miến lươn, phở cuốn, cà phê trứng, dê núi + cơm cháy, bún riêu lub bún ốc. Xôi może być w slocie opcjonalnym. Żadne danie w A nie powtarza się, wyjątek: phở maks. 2×. Bún thang — dodaj tylko, jeśli znajdziesz lokal spełniający progi 2 i 4.
6. Źródła: każde A ma ≥ 2 źródła (Google lub TripAdvisor + jedno z: Michelin Guide, Foody.vn, artykuł/blog ≤ 12 miesięcy), każde B ≥ 1. Miejsce bez źródła = NIEZWERYFIKOWANE, zostaje baseline, nie wchodzi do A.
7. Nie wymyślaj: adres, godziny, cena i ocena pochodzą ze źródła z URL i datą.

## 6. Pytania do rozstrzygnięcia (odpowiedzi w plan.md)

1. Chả Cá Thăng Long — który lokal jest właściwy (17A Chả Cá vs Đường Thành 6B / 19–31) i lepiej oceniany?
2. Czy w Hoàn Kiếm istnieje bún thang ≥ 4,2 przy ≥ 200 opiniach?
3. S6: czy przy Văn Miếu jest bún chả ≥ 4,2 (Sinh Từ ma 3,6), które uzasadnia rezygnację z objazdu do Hương Liên?
4. S13: Quán Ăn Ngon pracuje 02.09? Leży poza strefą zamknięć? Jest lepsza opcja w Starym Mieście pracująca w święto?
5. S9: 995 Trần Hưng Đạo leży na trasie CT01 → Hang Múa? Jeśli nie — lokal na faktycznej trasie.
6. O3: opcje śniadania w Nội Bài T1 (loty krajowe, po odprawie) i godziny.
7. Sezon cốm: gdzie kupić świeży cốm / bánh cốm w Starym Mieście (Nguyên Ninh, 11 Hàng Than — potwierdź).

## 7. Metoda pracy

- Narzędzia: jeśli masz skonfigurowane MCP (Google Maps / Places, Notion) — używaj; w przeciwnym razie wyszukiwanie i pobieranie stron. Szukaj po wietnamsku i angielsku: „[nazwa] giờ mở cửa", „[nazwa] Michelin Guide", „[nazwa] TripAdvisor", „[nazwa] nghỉ lễ 2/9".
- Notion — tylko odczyt, opcjonalnie: strona „Plan dzień po dniu", ID `3bcc65ed-1981-812f-8f91-e6091c56d6a8`.
- Nie modyfikuj Notion, kalendarza ani plików poza `hanoi-food/`.
- Kolejność: (1) zweryfikuj baseline — co odpada i dlaczego; (2) szukaj lepszych A tam, gdzie baseline nie spełnia progów lub istnieje wyraźnie lepsza opcja (cena / dystans / ocena / godziny); (3) dobierz B; (4) test spójności: godziny, dystanse, powtórzenia dań, święto.
- Po każdej turze: jedna linia postępu „sloty gotowe X/13, niezweryfikowane Y, otwarte pytania Z".

## 8. Format wyniku

`hanoi-food/plan.md`, po polsku, nazwy miejsc i dań po wietnamsku z diakrytykami:

- Sekcja na każdy dzień. Dla każdego slotu: Okno | Kotwica | **A:** nazwa, adres, dystans od kotwicy (m pieszo; Ninh Bình: min jazdy), godziny w tym dniu, cena/os., danie do zamówienia, ocena (liczba opinii, źródło), URL | **B:** to samo | **Zmiana vs baseline:** TAK/NIE + jedno zdanie dlaczego.
- Na końcu sekcje: „Zmiany vs baseline" (lista), „Niepewności" (lista), „Odpowiedzi na pytania z sekcji 6", „Gotówka dziennie" (szacunek na dwoje), „Zasady dnia" (maks. 5 punktów: godziny szczytu, święto, prowizje kierowcy).

`hanoi-food/weryfikacja.md`: tabela wszystkich sprawdzonych miejsc (co najmniej baseline + plan): nazwa | adres | ocena / liczba opinii | godziny w dniu slotu | źródło 1 (URL, data) | źródło 2 (URL, data) | werdykt (A / B / odrzucone + powód).

## 9. Komenda /goal

Limit warunku to 4000 znaków — poniższy ma ok. 2600. Wklej w całości w Claude Code w folderze z `brief.md`.

```text
/goal Przeczytaj hanoi-food/brief.md i zoptymalizuj plan jedzenia według niego. Cel jest spełniony, gdy WSZYSTKIE warunki poniżej są prawdziwe i widoczne w transkrypcie:
1) Istnieje hanoi-food/plan.md z 13 slotami S1–S13 z briefu; każdy ma opcję A i B, a każda z nich zawiera: nazwę, adres, dystans od kotwicy (m pieszo; Ninh Bình: min jazdy), godziny otwarcia w dniu slotu potwierdzone źródłem, cenę na osobę, danie do zamówienia, ocenę z liczbą opinii i URL źródła.
2) Każde A i B jest otwarte przez całe okno slotu w danym dniu tygodnia. Dla S12 i S13 (01–02.09, Quốc khánh) jest sprawdzona informacja o pracy w święto albo jawna adnotacja „brak informacji" — wtedy B jest dużym lokalem pracującym codziennie.
3) Progi z sekcji 5 briefu (ocena ≥ 4,0 przy ≥ 100 opiniach, dystanse, ceny) są spełnione albo wyjątek jest jawnie oznaczony i uzasadniony jednym zdaniem.
4) Lista dań z sekcji 5 jest w całości pokryta przez opcje A; żadne danie poza phở (maks. 2×) nie powtarza się w A.
5) Żadne miejsce z sekcji 4 (odrzucone) nie występuje w planie.
6) Istnieje hanoi-food/weryfikacja.md z tabelą wszystkich sprawdzonych miejsc (co najmniej baseline + plan): dwa źródła (URL + data) dla każdego A, jedno dla każdego B; wpisy bez źródła są oznaczone NIEZWERYFIKOWANE i nie ma ich w A.
7) plan.md ma sekcje „Zmiany vs baseline" (każda zmiana z jednym zdaniem: cena, dystans, ocena lub godziny), „Niepewności", „Odpowiedzi na pytania z sekcji 6" (7 odpowiedzi, każda ze źródłem albo „nie ustalono"), „Gotówka dziennie" i „Zasady dnia".
8) Na końcu wypisujesz w transkrypcie pełną tabelę S1–S13 (A, B, godziny, dystans, zmiana T/N) oraz liczby: sloty gotowe, wyjątki, pozycje niezweryfikowane. Bez tej tabeli na ekranie cel nie jest spełniony.
Ograniczenia: nie wymyślaj miejsc, adresów ani godzin — brak źródła oznacza brak wpisu w A; nie zapisuj niczego poza folderem hanoi-food/; nie modyfikuj Notion ani kalendarza; po każdej turze podaj jedną linię postępu „sloty X/13, niezweryfikowane Y, pytania Z". Zatrzymaj się i zaraportuj stan po 25 turach lub 90 minutach, nawet jeśli cel nie jest spełniony.
```

Wariant bez okna interaktywnego: `claude -p "/goal …"` z tym samym warunkiem (dodaj `--output-format stream-json --verbose`, inaczej nic nie wypisze do końca pracy).
