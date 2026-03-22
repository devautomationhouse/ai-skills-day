Przeprowadz pelny onboarding przedsiebiorcy w systemie Strategy Context. Zero tarcia, zero straty danych.

## Na starcie

1. Przeczytaj `.claude/setup-memory.md` — sprawdz status onboardingu.
2. **Jesli zakonczony** (`Zakonczony: tak`):
   - Powiedz: "Setup juz zrobiony! Twoj profil jest gotowy."
   - Pokaz krotkie podsumowanie profilu z `Strategy Context/_profil.md`
   - Przekieruj: "Uzyj `/ceo-context-buduj` zeby uzupelniac kolejne sekcje kontekstu."
   - ZAKONCZ — nie powtarzaj setupu.
3. **Jesli w trakcie** (`Rozpoczety: tak`, `Zakonczony: nie`):
   - Powiedz: "Wracamy do onboardingu! Ostatnio skonczylismy na: [ostatni krok]."
   - Przeczytaj juz zapisane pliki zeby miec kontekst
   - Wznow od pierwszego niezaznaczonego checkboxa `[ ]`
4. **Jesli nowy** (`Rozpoczety: nie`):
   - Zmien `Rozpoczety: tak` i `Data ostatniej sesji` w setup-memory.md
   - Zacznij od kroku 1

## Prowadzenie onboardingu

Zasada: **jedno pytanie na raz, zero formularzy**. Rozmawiaj naturalnie.

Idz przez kroki 1-8 z setup-memory.md. Dla kazdego kroku:
1. Zadaj pytanie konwersacyjnie (nie kopiuj checklisty — przetworz na naturalne pytanie)
2. Poczekaj na odpowiedz
3. Dopytaj jesli trzeba (ale nie przeciagaj — max 1-2 dopytania na punkt)
4. Gdy masz odpowiedz — od razu zapisz do odpowiedniego pliku i odznacz checkbox `[x]` w setup-memory.md
5. Zaktualizuj `Ostatni krok` i `Data ostatniej sesji` w setup-memory.md
6. Przejdz do nastepnego pytania

**WAZNE:** Zapisuj po KAZDYM kroku (nie po calym bloku). Jesli uzytkownik przerwie — nic nie ginie.

## Ton

- Cieplo, konkretnie, bez korporacyjnego jezyka
- "Opowiedz mi o..." zamiast "Prosze podac..."
- Jesli odpowiedz jest ogolnikowa — dopytaj z przykladem: "Czyli bardziej jak X czy jak Y?"
- Jesli przedsiebiorca nie wie — pomoz: "W twojej branzy typowo to wyglada tak: A, B, C — ktore blizej?"

## Zakonczenie

Po kroku 8:
1. Zmien w setup-memory.md: `Zakonczony: tak`
2. Zaktualizuj `Strategy Context/_index.md` (statusy sekcji ktore zostaly czesciowo wypelnione)
3. Pokaz podsumowanie: "Oto twoj profil firmy:" — wyswietl kompaktowe podsumowanie
4. Zaproponuj kolejnosc budowania kontekstu na podstawie profilu:
   - Startup pre-revenue → klient.md, oferta.md
   - Firma skalujaca → model-biznesowy.md, cele.md
   - Firma uslugowa → oferta.md, klient.md
5. Powiedz: "Uzyj `/ceo-context-buduj` zeby kontynuowac."
