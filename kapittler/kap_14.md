{% include navbar.html %}{% include top-box.html %}

# Kapittel 14: Gjentatte spill

Hvorfor kan samarbeid være rasjonelt selv når det lønner seg å avvike i et engangsspill? Vi studerer gjentatte interaksjoner, diskontering, troverdige reaksjoner og verdien av å bevare et langsiktig samarbeid.

## Dette skal du kunne etter kapittelet

- Skille mellom engangsspill, spill med et kjent endelig antall runder og spill med uendelig eller ubestemt horisont.
- Bruke baklengs induksjon i et endelig gjentatt fangens dilemma.
- Beregne diskontert nytte og forklare hva diskonteringsfaktoren betyr.
- Analysere grim trigger og begrenset straff i et uendelig gjentatt fangens dilemma.
- Bruke én-avviksprinsippet til å kontrollere troverdighet og delspillperfekt likevekt i enkle modeller.
- Forklare tit for tat og hvorfor ikke enhver gjengjeldelsesstrategi automatisk er delspillperfekt.
- Forstå hovedideen bak folketeoremet. Bevis og mer avanserte varianter er foreløpig supplerende stoff.

## Lesning

Relevante deler av Osborne, kapittel 14. Kompendiet behandler både den kjente endelige horisonten og samarbeid over tid. Se [pensumoversikten](../pensum.html) og [kapittel 5 om troverdighet](kap_05.html).

## Interaktiv egenøving: når lønner samarbeid seg?

Vi tar utgangspunkt i et uendelig gjentatt fangens dilemma. Spillerne observerer tidligere valg. Tallene i matrisen er henholdsvis A og Bs nytte i hver runde.

| A / B | Samarbeide | Avvike |
|---|---:|---:|
| Samarbeide | (3, 3) | (0, 4) |
| Avvike | (4, 0) | (1, 1) |

Sammenlign tre verdier: å fortsette gjensidig samarbeid, å avvike én gang og bli møtt med permanent gjensidig avvik (*grim trigger*), og å avvike én gang med én strafferunde før samarbeidet gjenopptas. I den siste modellen gjenopptas samarbeidet etter strafferunden uansett handlingene i den runden.

<div id="sok-repeat" style="border:1px solid #b4c8ce;border-radius:8px;padding:1.2rem;margin:1rem 0;max-width:100%;background:#f5fafb;color:#233541;">
  <label for="sok-delta"><strong>Diskonteringsfaktor (δ):</strong> <output id="sok-delta-val" for="sok-delta">0,40</output></label>
  <input type="range" id="sok-delta" min="0" max="0.95" step="0.01" value="0.4" style="width:100%;accent-color:#00758a;" />
  <div style="display:flex;justify-content:space-between;font-size:.9em;"><span>0 = bare i dag</span><span>0,95 = fremtiden veier tungt</span></div>
  <table style="width:100%;margin-top:1rem;">
    <thead><tr><th scope="col">Handlingsplan</th><th scope="col">Nåverdi</th><th scope="col">Forskjell fra samarbeid</th></tr></thead>
    <tbody>
      <tr><th scope="row">Samarbeid videre</th><td id="sok-coop">5,00</td><td>–</td></tr>
      <tr><th scope="row">Avvik – grim trigger</th><td id="sok-grim">4,67</td><td id="sok-gdiff">−0,33</td></tr>
      <tr><th scope="row">Avvik – én strafferunde</th><td id="sok-short">5,20</td><td id="sok-sdiff">+0,20</td></tr>
    </tbody>
  </table>
  <div role="status" aria-live="polite">
    <p id="sok-gstatus"><strong>Grim trigger:</strong> Samarbeid kan opprettholdes.</p>
    <p id="sok-sstatus"><strong>Én strafferunde:</strong> Avvik er lønnsomt.</p>
  </div>
  <div style="display:flex;gap:.5rem;flex-wrap:wrap;">
  <button type="button" data-delta="0.25" style="padding:.5rem .9rem;background:#fff;color:#00576a;border:1px solid #00758a;border-radius:5px;cursor:pointer;">Prøv δ = 0,25</button>
  <button type="button" data-delta="0.4" style="padding:.5rem .9rem;background:#fff;color:#00576a;border:1px solid #00758a;border-radius:5px;cursor:pointer;">Prøv δ = 0,40</button>
  <button type="button" data-delta="0.6" style="padding:.5rem .9rem;background:#fff;color:#00576a;border:1px solid #00758a;border-radius:5px;cursor:pointer;">Prøv δ = 0,60</button>
  </div>
  <noscript><p>Aktiver JavaScript for å endre diskonteringsfaktoren. Du kan fortsatt løse oppgaven manuelt.</p></noscript>
</div>
<script>
(function () {
  const el = id => document.getElementById(id);
  const delta = el('sok-delta');
  const fmt = x => x.toLocaleString('nb-NO',{minimumFractionDigits:2,maximumFractionDigits:2});
  function diff(x) { return (x > 1e-9 ? '+' : x < -1e-9 ? '−' : '') + fmt(Math.abs(x)); }
  function render() {
    const d=Number(delta.value), c=3/(1-d), g=4+d/(1-d), s=4+d+d*d*c;
    el('sok-delta-val').textContent=fmt(d);
    el('sok-coop').textContent=fmt(c);el('sok-grim').textContent=fmt(g);el('sok-short').textContent=fmt(s);
    el('sok-gdiff').textContent=diff(g-c);el('sok-sdiff').textContent=diff(s-c);
    el('sok-gstatus').textContent='Grim trigger: '+(g-c<=1e-9?'Samarbeid kan opprettholdes.':'Avvik er lønnsomt.');
    el('sok-sstatus').textContent='Én strafferunde: '+(s-c<=1e-9?'Samarbeid kan opprettholdes.':'Avvik er lønnsomt.');
  }
  delta.addEventListener('input',render);
  el('sok-repeat').querySelectorAll('button[data-delta]').forEach(b=>b.addEventListener('click',()=>{delta.value=b.dataset.delta;render();}));
  render();
})();
</script>

**Spørsmål:** Når verdien av fremtidig samarbeid øker, hvilken straffemekanisme kan først gjøre samarbeidet selvhåndhevende? Hva kan være fordelen med å gjenoppta samarbeid etter en begrenset reaksjon?

<details>
<summary>Vis tersklene og beregningene</summary>
<p>Samarbeid gir nåverdien 3/(1 − δ). Avvik under grim trigger gir 4 + δ/(1 − δ). Samarbeid er minst like godt når δ ≥ 1/3. Ved én strafferunde får avvikeren 4 + δ + 3δ²/(1 − δ), og samarbeid er minst like godt når δ ≥ 1/2. I straffefasen er gjensidig avvik Nash-likevekt i engangsspillet, slik at reaksjonen i begge modellene er troverdig.</p>
</details>

## Videoressurser

[Gjentatt fangens dilemma (endelig antall runder)](https://www.youtube.com/watch?v=CO3-796fGv8&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=57) – hvorfor kjent slutt kan føre til gjensidig avvik ved baklengs induksjon.

[Diskonteringsfaktoren i gjentatte spill](https://www.youtube.com/watch?v=xZdSkOG2jW8&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=58) – verdien av fremtidig nytte.

[Gjentatte spill og samarbeid](https://www.youtube.com/watch?v=p7op0L--Grc&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=59) – hvordan samarbeid kan støttes av fremtidige insentiver.

[Straffestrategier i gjentatte spill](https://www.youtube.com/watch?v=unU2NnAWfdQ&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=60) – ulike reaksjoner på avvik.

[Grim trigger-strategien](https://www.youtube.com/watch?v=8jBouAQt9EY&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=61) – samarbeid så lenge ingen avviker.

[Folk theorem](https://www.youtube.com/watch?v=I_Ug4vHHtGo&list=PLKI1h_nAkaQoDzI4xDIXzx6U2ergFmedo&index=61) – hovedideen om flere mulige likevektsutfall; avansert tilleggsstoff.

### Tilleggsressurser på engelsk

Frivillige forelesninger fra Ben Polak, Yale University:

- [Repeated Games: Cooperation vs. the End Game](https://oyc.yale.edu/economics/econ-159/lecture-21) – hvorfor forventninger om fremtiden påvirker dagens insentiver.
- [Repeated Games: Cheating, Punishment, and Outsourcing](https://oyc.yale.edu/economics/econ-159/lecture-22) – troverdighet, varig og begrenset straff og økonomiske anvendelser.

## Forelesningsmateriell

Oppdaterte ressurser for våren 2027 kommer i [Canvas](https://uit.instructure.com/).
