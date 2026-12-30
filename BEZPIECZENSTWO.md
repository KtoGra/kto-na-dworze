# Bezpieczeństwo i prywatność

## Stan wersji testowej

| Obszar | Jak jest |
|---|---|
| Dane | Profil, obecność i godziny zostają w przeglądarce użytkownika. Nie ma serwera ani bazy. |
| Lokalizacja | Używana tylko w telefonie, po zgodzie. Nie jest zapisywana ani wysyłana. Serwer mapy widzi, jaki fragment mapy jest oglądany. |
| Klucze API | Aplikacja nie używa żadnych kluczy, więc nie ma czego wykraść z kodu. |
| Logowanie | Nie ma kont ani haseł. Profil jest tylko na danym urządzeniu. |
| Szyfrowanie | Połączenie przez HTTPS. Danych w przeglądarce aplikacja nie szyfruje, chroni je blokada telefonu. |
| Zewnętrzne serwery | Tylko GitHub (strona), OpenFreeMap (mapa) i OpenStreetMap (mapa zapasowa). Czcionki i biblioteki są w repozytorium. Inne połączenia blokuje CSP. |
| Dziennik błędów | Tylko lokalnie, 20 ostatnich wpisów, bez pseudonimu, miejsc i położenia. |

## Wymagania przed podłączeniem bazy i prawdziwych graczy

- [ ] Administrator danych i kontakt wpisane w aplikacji
- [ ] Ocena skutków dla ochrony danych (DPIA) i konsultacja z prawnikiem: lokalizacja i dzieci
- [ ] Umowa powierzenia danych z dostawcą bazy, serwer w Unii Europejskiej
- [ ] Logowanie linkiem z e-maila lub przez Google, bez własnych haseł w aplikacji
- [ ] Potwierdzenie zgody rodzica dla osób poniżej 16 lat
- [ ] Reguły dostępu w bazie: każdy zapisuje tylko swoje dane, a obecność dostają wyłącznie znajomi zatwierdzeni przez rodziców obu stron. Obcy i gość nie dostają nic, także liczby osób
- [ ] Powiadomienia wysyła serwer, tylko do zatwierdzonych znajomych i rodzica, z ciszą nocną
- [ ] Pseudonim albo samo imię (bez nazwiska), widoczne tylko dla zatwierdzonych znajomych, bez wyszukiwarki dzieci, bez czatu i zdjęć
- [ ] „Blisko” liczone od okolicy ustawionej przez rodzica, bez śledzenia telefonu dziecka
- [ ] W kodzie tylko klucz publiczny. Klucz administracyjny wyłącznie na serwerze, nigdy w repozytorium
- [ ] Klucz map (jeśli będzie) ograniczony do adresu strony i z limitem kosztów
- [ ] Limity prób logowania i zapisów, sprawdzanie czasu po stronie serwera
- [ ] Szyfrowanie bazy i kopii zapasowych u dostawcy
- [ ] Logi bezpieczeństwa: logowania, usunięcia, zgłoszenia, bez położenia, kasowane po ustalonym czasie
- [ ] Automatyczne kasowanie obecności po jej zakończeniu
- [ ] Plan na wyciek danych: zgłoszenie do UODO w ciągu 72 godzin, gdy wymaga tego RODO

Znalazłeś lukę? Nie opisuj jej publicznie, tylko napisz do właściciela repozytorium.
