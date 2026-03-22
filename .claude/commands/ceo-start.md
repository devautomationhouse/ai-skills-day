Zaladuj pelny kontekst strategiczny firmy na poczatek rozmowy.

Ta komenda to ZAWSZE poczatek sesji z CEO. Laduje caly kontekst zeby Claude mial pelny obraz.

## Co zrobic

1. Przeczytaj WSZYSTKIE pliki w `Strategy Context/` ktore maja jakiekolwiek wypelnione sekcje (nie [PUSTE]):
   - `_profil.md` — ZAWSZE, jako pierwszy
   - `wizja-i-misja.md`
   - `klient.md`
   - `oferta.md`
   - `model-biznesowy.md`
   - `rynek.md`
   - `cele.md`
   - `komunikacja.md`
   - Wszelkie dodatkowe sekcje ktore mogly powstac przez `/ceo-context-buduj`

2. Przeczytaj `Strategy History/` — zaladuj ostatnie 3 sesje (jesli istnieja) zeby miec kontekst historyczny.

3. Przeczytaj `Strategy Context/_index.md` — status wszystkich sekcji.

4. Pokaz uzytkownikowi krotkie podsumowanie:

```
Kontekst zaladowany.

Firma: [nazwa] | Branza: [branza] | Model: [model] | Etap: [etap]
Sekcje gotowe: X/Y
Ostatnia sesja: [data i temat z Strategy History]

Czym sie dzis zajmujemy?
```

5. **Jesli profil jest pusty** — powiedz: "Nie masz jeszcze profilu firmy. Zacznij od `/ceo-setup`."

6. Od tego momentu — odpowiadaj na pytania uzytkownika majac pelny kontekst firmy. Kazda odpowiedz powinna uwzgledniac branze, model, etap i caly zebrany kontekst.
