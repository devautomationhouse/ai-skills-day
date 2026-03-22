Pokaz pelny status kontekstu strategicznego.

## Co zrobic

1. Przeczytaj `.claude/setup-memory.md` — status onboardingu.
2. Przeskanuj WSZYSTKIE pliki w `Strategy Context/` — zbierz rzeczywiste statusy sekcji (nie ufaj _index.md, sprawdz pliki).
3. Przeczytaj `Strategy History/` — ile sesji, kiedy ostatnia.
4. Jesli `_index.md` jest nieaktualny — zaktualizuj go.

5. Pokaz czytelny dashboard:

```
══════════════════════════════════════
STRATEGY CONTEXT — STATUS
══════════════════════════════════════

Setup:          [zakonczony / w trakcie krok X / nierozpoczety]
Firma:          [nazwa — z profilu, jesli wypelniony]

SEKCJE:
  Gotowe        [X]  [lista nazw]
  W trakcie     [X]  [lista nazw]
  Puste         [X]  [lista nazw]
  Do aktualizacji [X]  [lista nazw]

HISTORIA:
  Sesji zapisanych: [X]
  Ostatnia sesja:   [data — temat]

POSTEP:         [X/Y sekcji gotowych] [pasek postepu]
══════════════════════════════════════
```

6. Zaproponuj nastepny krok:
   - Jesli setup niezrobiony → `/ceo-setup`
   - Jesli sa puste sekcje → `/ceo-context-buduj`
   - Jesli wszystko gotowe → `/ceo-context-analiza`
