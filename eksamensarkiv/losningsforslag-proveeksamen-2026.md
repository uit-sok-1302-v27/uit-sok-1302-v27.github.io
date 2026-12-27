{% include navbar.html %}
{% include top-box.html %}

# Løsningsforslag – prøveeksamen 2026

[Åpne oppgavesettet (PDF)](sok-1302-proveeksamen-2026.pdf) · [Tilbake til eksamensoversikten](../Eksamen.html)

Dette er et studentrettet løsningsforslag til 2026-settet, ikke en ny sensorveiledning. Forsøk først å løse oppgavene selv. Alternative korrekte fremgangsmåter er mulige.
## Del 1: Flervalgsoppgaver

| Nr. | Svar | Begrunnelse |
|---:|:---:|---|
| 1 | B | Alle spillerne spiller en beste respons. |
| 2 | C | Beste respons er eget optimale valg gitt andres valg. |
| 3 | D | Strengt dominant betyr bedre enn alle alternativene uansett motspillerens valg. |
| 4 | C | En blandet strategi er en sannsynlighetsfordeling over rene strategier. |
| 5 | D | Randomisering gjør utfallet usikkert, så relevant nytte er forventet payoff. |
| 6 | C | Matching Pennies har ingen ren Nash-likevekt. |
| 7 | C | I dette sekvensielle spillet kan senere spillere observere tidligere valg. |
| 8 | B | Strategiprofilen må være Nash-likevekt i hvert delspill. |
| 9 | C | Cournot har kvantum som strategisk variabel. |
| 10 | D | I standard Bertrand-modellen presses pris til marginalkostnaden. |

## Del 2: Forklar med egne ord

1. **Nash-likevekt i rene og blandede strategier:** Ingen spiller kan forbedre forventet payoff ved ensidig å avvike gitt de øvriges strategier. I en ren likevekt velges strategiene med sikkerhet; i en ikke-degenerert blandet likevekt randomiserer minst én spiller.
2. **Beste respons og beste-responsfunksjon:** En beste respons maksimerer egen payoff gitt motspillerens valg. En beste-responsfunksjon beskriver hvordan det optimale valget avhenger av andre spilleres valg. Ved flere like gode alternativer bruker vi presist begrepet beste-responskorrespondanse.
3. **Dominant og dominert strategi:** En strengt dominant strategi er strengt bedre enn alle alternativer uansett motspillerens valg. En strengt dominert strategi er strengt dårligere enn en annen strategi for alle motspillerens valg. Ved svak dominans tillates lik payoff i noen tilfeller, men det må være en streng forbedring i minst ett tilfelle.
4. **Delspillperfekt Nash-likevekt:** En strategiprofil som er Nash-likevekt i alle delspill, inkludert hele spillet. Den må være rasjonell også utenfor den faktiske likevektsstien.

## Del 3: Problemløsningsoppgaver

### Oppgave 3.1 – Normalformspill (15 poeng)

| Spiller 1 / Spiller 2 | L | R |
|---|---:|---:|
| U | (3, 2) | (0, 0) |
| D | (1, 1) | (2, 3) |

**a)** Spiller 1: U mot L (3 > 1), D mot R (2 > 0). Spiller 2: L mot U (2 > 0), R mot D (3 > 1).

**b)** Rene Nash-likevekter: (U,L) og (D,R).

**c)** Dette er en koordineringsvariant av Battle of the Sexes: begge ønsker koordinering, men spiller 1 foretrekker (U,L) og spiller 2 (D,R).

**d)** La p = Pr(U) og q = Pr(L). Forventet payoff for spiller 1: 3q ved U, q + 2(1 − q) ved D. Indifferens gir 3q = 2 − q, altså q = 1/2. For spiller 2 er forventet payoff 2p + (1 − p) ved L, 3(1 − p) ved R. Indifferens gir 1 + p = 3 − 3p, altså p = 1/2.

**Blandet Nash-likevekt: p = q = 1/2.** Begge får forventet payoff 1,5.

### Oppgave 3.2 – Matching Pennies (15 poeng)

| Spiller 1 / Spiller 2 | Venstre | Høyre |
|---|---:|---:|
| Opp | (1, −1) | (−1, 1) |
| Ned | (−1, 1) | (1, −1) |

**a)** Ingen ren Nash-likevekt. Spiller 1 ønsker å matche, spiller 2 ønsker å velge ulikt. Ved enhver ren strategiprofil ønsker minst én spiller å avvike.

**b)** Hvis spiller 1 blir forutsigbar, kan spiller 2 systematisk velge motsatt. Hvis spiller 2 blir forutsigbar, kan spiller 1 matche. Tilfeldige valg hindrer dette.

**c)** La p = Pr(Opp) og q = Pr(Venstre). For spiller 1 får vi 2q − 1 = 1 − 2q, slik at q = 1/2. For spiller 2 får vi 1 − 2p = 2p − 1, slik at p = 1/2.

**Blandet Nash-likevekt: p = q = 1/2.** Forventet payoff er null for begge.

**d)** Summen av spillernes payoffs er null i alle celler, altså et nullsumspill.

### Oppgave 3.3 – Sekvensielt etableringsspill (15 poeng)

**a)** Spilltre (første payoff gjelder nykommeren):

<pre style="white-space:pre;overflow-x:auto;">
Nykommer
├── Ikke etablere → (0, 8)
└── Etablere → Etablert bedrift
    ├── Lav pris → (−2, −1)
    └── Høy pris → (4, 5)
</pre>

**b)** Den etablerte velger Høy pris etter etablering (5 > −1). Nykommeren forutser dette og etablerer seg (4 > 0). Delspillperfekt Nash-likevekt er (Etablere, Høy pris dersom etablering), med payoff (4,5).

**c)** En trussel om lav pris er ikke troverdig, fordi den etablerte bedriften foretrekker høy pris når nykommeren faktisk har etablert seg.

### Oppgave 3.4 – Cournot (15 poeng)

**a)** P = 100 − q₁ − q₂, marginalkostnad 40. Profittfunksjonene (uten faste kostnader) er π₁ = (60 − q₁ − q₂)q₁ og π₂ = (60 − q₁ − q₂)q₂.

**b)** Førsteordensbetingelsene er 60 − 2q₁ − q₂ = 0 og 60 − q₁ − 2q₂ = 0. Beste responser: BR₁(q₂) = maks(0, 30 − q₂/2) og BR₂(q₁) = maks(0, 30 − q₁/2). Andrederivert er −2.

**c)** Løs de to førsteordensbetingelsene samtidig. Ved subtraksjon får vi q₁ = q₂ = q. Dermed 3q = 60, og q = 20.

**d)** Q = 40, P = 100 − 40 = 60, og hver bedrift får π = (60 − 40) · 20 = 400. Begge velger beste respons på den andres kvantum, så resultatet er en Nash-likevekt.

[Repetér normalformspill](../kapittler/kap_02.html) · [Repetér markedsmodellene](../kapittler/kap_03.html)
