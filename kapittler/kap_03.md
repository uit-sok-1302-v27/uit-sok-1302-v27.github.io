{% include navbar.html %}{% include top-box.html %}

# Kapittel 3: Nash-likevekt – anvendelser

I del 3 av emnet sammenligner vi frikonkurranse, monopol, Cournot-, Bertrand- og Stackelberg-konkurranse. Vi bruker én felles markedsmodell for å isolere betydningen av hva bedriftene velger (pris eller kvantum), antall bedrifter og rekkefølgen på trekkene. Stackelberg bygger på [sekvensielle spill i kapittel 5](kap_05.html) og utdypes i [kapittel 6](kap_06.html).

## Dette skal du kunne

- Bruke frikonkurranse og monopol som referansepunkter.
- Utlede beste responser og Nash-likevekt i Cournot-modellen.
- Forklare Bertrand-resultatet og hvilke antakelser det avhenger av.
- Bruke baklengs induksjon i Stackelberg-modellen.
- Sammenligne pris, produksjon, profitt og samfunnsøkonomisk overskudd på tvers av modellene.

## Interaktiv øvelse: samme marked, ulike spilleregler

Anta invers etterspørsel P = a − Q (med pris lik null hvis Q overstiger a), homogen vare, identisk konstant marginalkostnad c, ingen faste kostnader og ingen kapasitetsbegrensninger. Bertrand har kontinuerlige priser og lik deling ved lik pris. Stackelberg-lederens kvantum er bindende og observeres av følgeren. Endre a og c og sammenlign likevektene.

<div id="marked-modell" style="padding:1rem;border:1px solid #b9cbd6;border-radius:8px;margin:1rem 0;">
  <label for="marked-a">Etterspørselens skjæringspunkt a: <strong id="marked-a-val">100</strong></label>
  <input id="marked-a" type="range" min="60" max="160" step="5" value="100" style="width:100%;">
  <label for="marked-c">Marginalkostnad c: <strong id="marked-c-val">20</strong></label>
  <input id="marked-c" type="range" min="5" max="50" step="5" value="20" style="width:100%;">
  <button id="marked-reset" type="button">Tilbakestill</button>
  <p id="marked-status" aria-live="polite">P = 100 − Q, c = 20</p>
  <div style="overflow-x:auto;">
  <table style="width:100%;font-variant-numeric:tabular-nums;">
    <thead><tr><th scope="col">Modell</th><th scope="col">Pris</th><th scope="col">Kvantum</th><th scope="col">Profitt (samlet)</th><th scope="col">Konsumentoverskudd</th><th scope="col">Samlet overskudd</th><th scope="col">Dødvektstap</th></tr></thead>
    <tbody>
      <tr data-share="1"><th scope="row">Frikonkurranse</th><td>20</td><td>80</td><td>0</td><td>3200</td><td>3200</td><td>0</td></tr>
      <tr data-share="0.5"><th scope="row">Monopol</th><td>60</td><td>40</td><td>1600</td><td>800</td><td>2400</td><td>800</td></tr>
      <tr data-share="cournot"><th scope="row">Cournot (2)</th><td>46,67</td><td>53,33</td><td>1422,22</td><td>1422,22</td><td>2844,44</td><td>355,56</td></tr>
      <tr data-share="1"><th scope="row">Bertrand (2)</th><td>20</td><td>80</td><td>0</td><td>3200</td><td>3200</td><td>0</td></tr>
      <tr data-share="0.75"><th scope="row">Stackelberg</th><td>40</td><td>60</td><td>1200</td><td>1800</td><td>3000</td><td>200</td></tr>
    </tbody>
  </table>
  </div>
  <p id="marked-detail">Cournot: 26,67 enheter per bedrift. Stackelberg: lederen 40, følgeren 20.</p>
  <small>Samlet overskudd = konsumentoverskudd + produsentoverskudd. Produsentoverskudd er lik profitt her fordi faste kostnader er null. Dødvektstap måles mot frikonkurranse.</small>
</div>
<script>
(() => {
  const root = document.getElementById('marked-modell');
  const a = root.querySelector('#marked-a');
  const c = root.querySelector('#marked-c');
  const fmt = n => n.toLocaleString('nb-NO', {maximumFractionDigits:2});
  function update() {
    const A = Number(a.value), C = Number(c.value), D = A-C;
    root.querySelector('#marked-a-val').textContent = A;
    root.querySelector('#marked-c-val').textContent = C;
    root.querySelector('#marked-status').textContent = 'P = '+A+' − Q, c = '+C;
    root.querySelectorAll('tr[data-share]').forEach(row => {
      const share = row.dataset.share === 'cournot' ? 2/3 : Number(row.dataset.share);
      const Q = share*D, P=A-Q, profit=(P-C)*Q, CS=Q*Q/2, TS=profit+CS;
      [P,Q,profit,CS,TS,Math.max(0,D*D/2-TS)].forEach((n,i) => row.cells[i+1].textContent=fmt(n));
    });
    root.querySelector('#marked-detail').textContent='Cournot: '+fmt(D/3)+' enheter per bedrift. Stackelberg: lederen '+fmt(D/2)+', følgeren '+fmt(D/4)+'.';
  }
  a.addEventListener('input',update); c.addEventListener('input',update);
  root.querySelector('#marked-reset').addEventListener('click', () => {a.value=100;c.value=20;update();});
  update();
})();
</script>

**Prøv selv:** Sett a = 90 og c = 30. Regn ut likevektene for hånd før du kontrollerer dem i tabellen. Hvorfor har Bertrand og frikonkurranse lik pris her, selv om markedene er organisert ulikt? Hvorfor produserer Stackelberg-lederen mer enn følgeren?

## Videoressurser

- [Introduksjon til oligopol og strategisk konkurranse](https://www.youtube.com/watch?v=Ft1MqdjFdOk&t=90s)
- [Cournot-modellen – kvantumskonkurranse](https://www.youtube.com/watch?v=JRi6ihGEmec&list=PLKI1h_nAkaQppKwAw3BuwMwe0IvmZ5oei&index=3)
- [Bertrand-modellen – priskonkurranse](https://www.youtube.com/watch?v=8NwCU1COXCs&list=PLKI1h_nAkaQppKwAw3BuwMwe0IvmZ5oei&index=10)

### Videre utforskning

- [Hotelling-modellen](https://www.youtube.com/watch?v=THVrl_2Mu1A&t=316s)
- [Lokalisering og produktdifferensiering](https://www.youtube.com/watch?v=jILgxeNBK_8)
- [Andreprisauksjon](https://www.youtube.com/watch?v=VUN-k_nfDts&t=1s)

Disse eksemplene er supplerende ressurser. Endelig pensumavgrensning kommer på [pensumsiden](../pensum.html).

## Forelesningsmateriell

Oppdatert kompendium og forelesningsmateriell for våren 2027 kommer. Se også [Canvas](https://uit.instructure.com/).
