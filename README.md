# Kroniki Cienia — Portal Społeczności i Baza Wiedzy

Oficjalna strona informacyjna turowej gry przeglądarkowej **Kroniki Cienia**.

- **Wersja gry:** 5.1.1 — stabilizacja zapisów; oprawa graficzna etap 1.1.5 wdrożona.
- **Zagraj:** https://markucjusz.github.io/kroniki-cienia/
- **Portal:** https://markucjusz.github.io/kroniki-cienia-portal/
- **Repozytorium gry:** https://github.com/markucjusz/kroniki-cienia
- **Historia zmian gry:** https://github.com/Markucjusz/kroniki-cienia/blob/main/CHANGELOG.md

## Najnowsza aktualizacja — etap 1.1.5: oprawa graficzna

Wdrożono odświeżenie wizualne gry: lokalne ilustracje SVG bohaterów, przeciwników, bossów i lokacji, spójniejszy interfejs oraz efekty wizualne walki. Zmiany zostały scalone do głównej gałęzi repozytorium gry. Użytkownik potwierdził poprawne działanie publicznej wersji po aktualizacji.

Mechanika, fabuła i system zapisów pozostały bez zmian. Test regresji zapisów dla wdrażanej wersji zakończył się sukcesem.

**Kolejny etap:** przygotowanie docelowych malarskich ilustracji w stylu painted dark fantasy. Prace rozpoczną się od Wojownika — Strażnika Popiołów, a następnie obejmą Maga i Łowcę Cieni. Każda klasa otrzyma wariant męski i żeński. Animacje pozostają na późniejszy etap.

## Stabilność zapisów — wersja 5.1.1

Wersja 5.1.1 wprowadza walidację i migrację lokalnych zapisów oraz możliwość odzyskania ostatniego zapisu z ekranu porażki. Odzyskana postać wraca do ostatniego zapisanego bezpiecznego stanu, zwykle sprzed rozpoczęcia walki. Zapis nadal jest przechowywany lokalnie w przeglądarce i nie synchronizuje się między urządzeniami.

Jeśli po aktualizacji masz stary zapis, gra spróbuje uzupełnić brakujące pola automatycznie. W przypadku uszkodzonych danych zachowywana jest kopia diagnostyczna, a gra uruchomi się bez kontynuacji tego zapisu.

## Struktura projektu portalu

- `index.html` — strona portalu z opisem świata, osadzoną grą i sekcją komentarzy.
- `style.css` — arkusz stylów portalu.
- `README.md` — opis portalu i informacje o bieżącej wersji gry.

## Plan rozwoju gry

1. **Oprawa graficzna:** wdrożone SVG; przygotowanie docelowego zestawu painted dla trzech klas.
2. **Mechanika:** głębszy system walki, rozwój umiejętności i różnorodniejszy ekwipunek.
3. **Kampania:** rozgałęziona kampania, reputacja, nowe misje i zakończenia.
4. **Powtarzalność:** Nowa Gra+, wyzwania oraz dodatkowe warianty trudności.

## Portfolio autora

Więcej aplikacji i projektów: [Project Lab — portfolio projektów](https://markucjusz.github.io/Project-Hub/).
