Sesja budowania kontekstu strategicznego — uzupelnianie sekcji i tworzenie nowych.

## Na starcie

1. Przeczytaj `.claude/setup-memory.md`. Jesli setup niezakonczony — powiedz "Najpierw dokoncz `/ceo-setup`" i ZAKONCZ.
2. Przeczytaj `Strategy Context/_profil.md` — zaladuj profil firmy do kontekstu.
3. Przeskanuj WSZYSTKIE pliki w `Strategy Context/` — zbierz statusy sekcji.
4. Pokaz uzytkownikowi dashboard:

```
KONTEKST STRATEGICZNY — status

Gotowe:     [lista sekcji]
W trakcie:  [lista sekcji]
Puste:      [lista sekcji]

Rekomendacja: [ktora sekcje warto uzupelnic nastepna i dlaczego]
```

5. Zapytaj:
   - **"Ktora sekcje chcesz uzupelnic?"** — pokaz liste dostepnych
   - **"A moze chcesz dodac nowa sekcje?"** — i zaproponuj 2-3 sekcje dopasowane do profilu firmy, np.:
     - Dla SaaS: `metryki-saas.md` (MRR, churn, expansion revenue)
     - Dla agencji: `procesy-delivery.md` (jak dostarczacie uslugi)
     - Dla e-commerce: `logistyka-i-fulfillment.md`
     - Dla B2B: `sales-process.md` (pipeline, etapy, narzedzia)
     - Uniwersalne: `zespol-i-kultura.md`, `finanse.md`, `partnerstwa.md`

## Budowanie wybranej sekcji

1. Przeczytaj wybrany plik szablonu (lub stworz nowy z pytaniami pomocniczymi jesli to nowa sekcja).
2. **Dostosuj pytania do profilu firmy** — branza i model z _profil.md ksztaltuja jakie pytania zadajesz.
3. Pytanie po pytaniu — jedno na raz, naturalnie, z dopytaniami.
4. Po zebraniu odpowiedzi — podsumuj co zapiszesz, poczekaj na OK.
5. Po akceptacji:
   - Zapisz do pliku, zmien statusy na [GOTOWE]
   - Zaktualizuj `Strategy Context/_index.md`
6. Sprawdz implikacje dla innych sekcji — zaproponuj aktualizacje jesli widzisz powiazania.
7. Zapytaj: "Kontynuujemy z inna sekcja?"

## Tworzenie nowej sekcji

Jesli uzytkownik chce nowa sekcje:
1. Ustal nazwe i zakres sekcji
2. Stworz plik w `Strategy Context/` z pytaniami pomocniczymi w komentarzach (ten sam format co inne szablony)
3. Dodaj do `Strategy Context/_index.md`
4. Zacznij wypelniac od razu

## Ton
Konsultant strategiczny, nie formularz. Dopytuj, rzucaj insighty, pomagaj nazwac to co przedsiebiorca czuje ale nie umie sformulowac.
