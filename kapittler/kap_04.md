{% include navbar.html %}{% include top-box.html %}

# Kapittel 4: Blandede strategier og Nash-likevekt

Blandede strategier er sannsynlighetsfordelinger over rene strategier. Vi bruker forventet nytte og beste respons for å finne Nash-likevekter når spillere kan randomisere. Vi ser også hvorfor en stabil blanding ikke nødvendigvis betyr at spillerne velger 50/50, og hvorfor en blandet likevekt kan eksistere samtidig med rene likevekter.

## Dette skal du kunne etter kapittelet

- Skille mellom rene og blandede strategier.
- Beregne forventet nytte og forklare hvorfor rangering av sikre utfall alene ikke er nok til å sammenligne lotterier.
- Finne beste responser mot en blandet strategi.
- Bruke indifferensbetingelser til å finne blandede Nash-likevekter i enkle spill.
- Kontrollere begge spillernes beste responser og at ubrukte strategier ikke gir høyere forventet nytte.
- Forklare hvorfor alle endelige spill har minst én Nash-likevekt når blandede strategier tillates.
- Tolke blandede strategier som randomisering, forventninger om andres valg eller fordeling av handlinger i en populasjon under passende forutsetninger.

## Lesning

Osborne, kapittel 4. Kompendiet om blandede strategier er under utvikling og bruker samme straffesparkmodell som øvelsen nedenfor. Se [pensumoversikten](../pensum.html).

## Interaktiv egenøving: straffespark

Skytteren maksimerer antall mål og keeperen minimerer dem. Tallene er hypotetiske forventede mål per ti forsøk, ikke statistikk fra faktiske kamper. Hver spiller velger retning uten å observere den andres aktuelle valg. Venstre og høyre er angitt fra samme perspektiv.

| Skytter / keeper | Venstre | Høyre |
|---|---:|---:|
| Venstre | 2 | 8 |
| Høyre | 6 | 2 |

Endre sannsynligheten for at hver spiller velger venstre. Høyre velges med den gjenværende sannsynligheten. Prøv å finne et punkt der begge spillerne er indifferente mellom retningene.

<div id="sok-mix" style="border:1px solid #b4c8ce;border-radius:8px;padding:1.2rem;margin:1rem 0;max-width:100%;background:#f5fafb;color:#233541;">
  <div style="display:flex;flex-wrap:wrap;gap:1.5rem;">
    <div style="flex:1;min-width:220px;">
      <label for="sok-p"><strong>Skytter: venstre</strong> <output id="sok-p-text" for="sok-p">20 %</output></label>
      <input type="range" id="sok-p" min="0" max="100" step="1" value="20" style="width:100%;accent-color:#00758a;" />
      <div style="font-size:.9em;">0 % = alltid høyre · 100 % = alltid venstre</div>
    </div>
    <div style="flex:1;min-width:220px;">
      <label for="sok-q"><strong>Keeper: venstre</strong> <output id="sok-q-text" for="sok-q">30 %</output></label>
      <input type="range" id="sok-q" min="0" max="100" step="1" value="30" style="width:100%;accent-color:#00758a;" />
      <div style="font-size:.9em;">0 % = alltid høyre · 100 % = alltid venstre</div>
    </div>
  </div>
  <table style="width:100%;margin-top:1rem;">
    <thead><tr><th scope="col">Valg</th><th scope="col">Venstre</th><th scope="col">Høyre</th><th scope="col">Beste respons</th></tr></thead>
    <tbody>
      <tr><th scope="row">Skytter (maksimerer mål)</th><td id="sok-sv">6,2</td><td id="sok-sh">3,2</td><td id="sok-s-br">Venstre</td></tr>
      <tr><th scope="row">Keeper (minimerer mål)</th><td id="sok-kv">5,2</td><td id="sok-kh">3,2</td><td id="sok-k-br">Høyre</td></tr>
    </tbody>
  </table>
  <p><strong>Forventede mål per 10 forsøk ved de valgte blandingene:</strong> <span id="sok-eg">3,8</span></p>
  <p id="sok-state" role="status" aria-live="polite"><strong>Ikke Nash-likevekt.</strong> Minst én spiller kan forbedre sitt resultat ved å endre egen strategi.</p>
  <button type="button" id="sok-show" style="padding:.5rem .9rem;border:1px solid #00758a;border-radius:5px;background:#fff;color:#00576a;cursor:pointer;">Vis blandet likevekt</button>
  <button type="button" id="sok-reset" style="padding:.5rem .9rem;margin-left:.4rem;border:1px solid #aab8bd;border-radius:5px;background:#fff;color:#233541;cursor:pointer;">Start på nytt</button>
  <noscript><p>Aktiver JavaScript for å bruke skyveknappene. Du kan fortsatt løse spillet manuelt fra matrisen.</p></noscript>
</div>
<script>
(function () {
  const el = id => document.getElementById(id);
  const p = el('sok-p'), q = el('sok-q');
  const fmt = x => x.toLocaleString('nb-NO', {minimumFractionDigits: 1, maximumFractionDigits: 2});
  function render() {
    const pp = Number(p.value) / 100, qq = Number(q.value) / 100;
    const sv = 8 - 6 * qq, sh = 2 + 4 * qq;
    const kv = 6 - 4 * pp, kh = 2 + 6 * pp;
    const expected = pp * sv + (1 - pp) * sh;
    el('sok-p-text').textContent = p.value + ' %';
    el('sok-q-text').textContent = q.value + ' %';
    el('sok-sv').textContent = fmt(sv); el('sok-sh').textContent = fmt(sh);
    el('sok-kv').textContent = fmt(kv); el('sok-kh').textContent = fmt(kh);
    el('sok-s-br').textContent = Math.abs(sv-sh) < 1e-9 ? 'Indifferent' : sv > sh ? 'Venstre' : 'Høyre';
    el('sok-k-br').textContent = Math.abs(kv-kh) < 1e-9 ? 'Indifferent' : kv < kh ? 'Venstre' : 'Høyre';
    el('sok-eg').textContent = fmt(expected);
    const eq = Math.max(sv,sh)-expected < 1e-9 && expected-Math.min(kv,kh) < 1e-9;
    el('sok-state').textContent = eq ? 'Nash-likevekt: ingen av spillerne kan forbedre forventet nytte ved et ensidig avvik.' : 'Ikke Nash-likevekt. Minst én spiller kan forbedre sitt resultat ved å endre egen strategi.';
  }
  p.addEventListener('input',render); q.addEventListener('input',render);
  el('sok-show').addEventListener('click',function(){p.value=40;q.value=60;render();});
  el('sok-reset').addEventListener('click',function(){p.value=20;q.value=30;render();});
  render();
})();
</script>

**Spørsmål:** Bruk skyveknappene til å undersøke hvorfor keeperens sannsynlighet bestemmes av skytterens nytteverdier, og omvendt. Hva skjer når begge velger 50/50? Beregn likevekten selv før du bruker knappen.

<details>
<summary>Vis beregningene</summary>
<p>La p være skytterens sannsynlighet for venstre, og q keeperens sannsynlighet for venstre. Skytteren er indifferent når 8 − 6q = 2 + 4q, altså q = 0,6. Keeperen er indifferent når 6 − 4p = 2 + 6p, altså p = 0,4. Forventet antall mål er 4,4 per ti forsøk. Begge spillernes blandinger er beste responser på hverandre.</p>
</details>

## Videoressurser

[Matching Pennies – spill uten ren Nash-likevekt](https://www.youtube.com/watch?v=fvEQujUcPv4&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=7) – hvorfor randomisering kan være nødvendig.

[Forventet payoff i blandede strategier](https://www.youtube.com/watch?v=aa8USttcDoE&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=8) – hvordan vi beregner forventet nytte.

[Beste respons under randomisering](https://www.youtube.com/watch?v=T_gxKly_ehs&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=9) – finn beste respons mot en sannsynlighetsfordeling.

[Finne Nash-likevekt i blandede strategier](https://www.youtube.com/watch?v=2BdBWmL8tJc&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=10) – beregning av likevektssannsynligheter.

[Indifferensbetingelsen](https://www.youtube.com/watch?v=4lEl4vDkML8&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=11) – hvorfor strategier som brukes med positiv sannsynlighet må gi lik, maksimal forventet nytte.

[Tolkning av blandede strategier](https://www.youtube.com/watch?v=3dd-IRedU0U&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=12) – ulike tolkninger av randomisering.

### Tilleggsressurser på engelsk

Frivillige forelesninger fra Ben Polak, Yale University:

- [Mixed Strategies in Theory and Tennis](https://oyc.yale.edu/economics/econ-159/lecture-9) – blandede strategier og anvendelser i sport.
- [Mixed Strategies in Baseball, Dating and Paying Your Taxes](https://oyc.yale.edu/economics/econ-159/lecture-10) – ulike tolkninger av blandede strategier og anvendelser, blant annet skattekontroll.

## Podkast

Oppdaterte ressurser for våren 2027 kommer i [Canvas](https://uit.instructure.com/).

## Forelesningsmateriell

Oppdaterte ressurser for våren 2027 kommer i [Canvas](https://uit.instructure.com/).
