{% include navbar.html %}
{% include top-box.html %}

# Løsningsforslag – kontinuasjonseksamen høsten 2026

[Åpne oppgavesettet (PDF)](sok-1302-eksamen-2026-konte.pdf) · [Tilbake til eksamensoversikten](../Eksamen.html)

Dette er et studentrettet løsningsforslag til 2026-settet, ikke en ny sensorveiledning. Forsøk først å løse oppgavene selv. Alternative korrekte fremgangsmåter er mulige.
## Del 1: Flervalgsoppgaver

| Nr. | Svar | Begrunnelse |
|---:|:---:|---|
| 1 | B | En strategi er en fullstendig plan. |
| 2 | A | Beste respons maksimerer egen payoff gitt andres strategier. |
| 3 | B | Ingen spiller tjener på et ensidig bytte. |
| 4 | B | Strengt dominant betyr strengt bedre enn enhver alternativ strategi for alle andres valg. |
| 5 | A | Strengt dominerte strategier fjernes stegvis. |
| 6 | C | Gjensidig avvik kan være dårligere for begge enn samarbeid. |
| 7 | B | Stag Hunt handler om koordinering og risiko. |
| 8 | C | Matching Pennies har ingen ren Nash-likevekt, men en blandet. |
| 9 | A | Spillerne ønsker koordinering, men har ulike favorittutvalg. |
| 10 | B | Alle strategier som brukes med positiv sannsynlighet må gi maksimal forventet payoff. |
| 11 | A | I denne typen sekvensielle spill observeres tidligere valg. |
| 12 | B | Baklengs induksjon starter ved siste beslutningsnode. |
| 13 | A | En trussel er ikke troverdig hvis den ikke er optimal når den skal utføres. |
| 14 | A | Delspillperfekthet krever Nash-likevekt i hvert delspill. |
| 15 | C | Cournot-bedriftene velger kvantum. |
| 16 | A | Beste respons gir optimalt kvantum gitt konkurrentens kvantum. |
| 17 | B | I standard Bertrand-modell blir pris lik marginalkostnad. |
| 18 | A | Framtidige belønninger og reaksjoner endrer dagens insentiver. |
| 19 | B | En høy diskonteringsfaktor gir framtidig payoff større vekt. |
| 20 | C | Tit-for-tat starter med samarbeid og kopierer deretter forrige handling. |

## Del 2: Definisjonsoppgaver

**2.1. Dominans.** En strengt dominant strategi gir høyere payoff enn alle spillerens alternativer uansett hva de andre gjør. En strengt dominert strategi gir lavere payoff enn en annen strategi uansett hva de andre gjør. Sistnevnte kan elimineres; gjentar vi dette etter hvert som spillet forenkles, kan vi redusere strategimengden og i enkelte spill finne likevekten direkte.

**2.2. Handling og strategi.** En handling er et konkret valg ved en beslutningsnode. En strategi er en komplett plan for alle spillerens mulige beslutningssituasjoner, også dem som ikke nås. Vi trenger hele planen for å vurdere avvik og rasjonalitet i delspill utenfor likevektsstien.

**2.3. Gjentatte spill.** I et gjentatt spill kan dagens avvik utløse framtidige reaksjoner. Samarbeid kan være selvhåndhevende når den kortsiktige gevinsten ved avvik er mindre enn nåverdien av tapt framtidig samarbeid. En høy diskonteringsfaktor gir framtidig payoff større vekt. Dette forutsetter blant annet at reaksjonene er troverdige. En kjent endelig horisont kan gi et annet resultat enn en uendelig eller ubestemt horisont.

## Del 3: Problemløsningsoppgaver

### Oppgave 3.1 – Rene og blandede strategier (25 poeng)

| Spiller 1 / Spiller 2 | Venstre | Høyre |
|---|---:|---:|
| Opp | (4, 2) | (0, 0) |
| Ned | (0, 0) | (2, 4) |

**a)** Spiller 1 velger Opp mot Venstre og Ned mot Høyre. Spiller 2 velger Venstre mot Opp og Høyre mot Ned. Rene Nash-likevekter: (Opp, Venstre) og (Ned, Høyre).

**b)** La p = Pr(Opp) og q = Pr(Venstre).

- U₁(Opp) = 4q, U₁(Ned) = 2(1 − q). Indifferens: 4q = 2 − 2q, så q = 1/3.
- U₂(Venstre) = 2p, U₂(Høyre) = 4(1 − p). Indifferens: 2p = 4 − 4p, så p = 2/3.

**Blandet Nash-likevekt: p = 2/3 og q = 1/3.** Forventet payoff er 4/3 for begge.

**c)** Beste-responskorrespondansene er:

| Betingelse | Spiller 1s beste respons |
|---|---|
| q < 1/3 | p = 0 |
| q = 1/3 | enhver p i [0,1] |
| q > 1/3 | p = 1 |

| Betingelse | Spiller 2s beste respons |
|---|---|
| p < 2/3 | q = 0 |
| p = 2/3 | enhver q i [0,1] |
| p > 2/3 | q = 1 |

<figure style="margin:1.25rem auto;max-width:560px;">
<svg viewBox="0 0 460 370" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Beste-responsdiagram for p og q: likevekter i (q,p) lik (0,0), (1/3,2/3) og (1,1)." style="width:100%;height:auto;background:#fff;color:#202020;">
<rect x="70" y="24" width="270" height="270" fill="#f8fafc" stroke="#ccc"/>
<g stroke="#ccd4db" stroke-dasharray="4 4"><path d="M160 24V294"/><path d="M70 114H340"/></g>
<g stroke="#333" stroke-width="1.5"><path d="M70 17V294H347" fill="none"/></g>
<path d="M70 294H160V24H340" fill="none" stroke="#176b9c" stroke-width="5" stroke-linejoin="round"/>
<path d="M70 294V114H340V24" fill="none" stroke="#c56a11" stroke-width="4" stroke-dasharray="9 5" stroke-linejoin="round"/>
<g fill="#222" stroke="white" stroke-width="1.5"><circle cx="70" cy="294" r="6"/><circle cx="160" cy="114" r="6"/><circle cx="340" cy="24" r="6"/></g>
<g font-family="sans-serif" font-size="14" fill="#222"><text x="56" y="312">0</text><text x="150" y="312">1/3</text><text x="336" y="312">1</text><text x="40" y="119">2/3</text><text x="52" y="29">1</text><text x="352" y="298">q</text><text x="60" y="14">p</text><text x="170" y="103">(1/3, 2/3)</text><text x="80" y="282">(0, 0)</text><text x="350" y="29">(1, 1)</text><text x="112" y="340">Spiller 1</text><text x="269" y="340">Spiller 2</text></g>
<path d="M70 335H103" stroke="#176b9c" stroke-width="5"/><path d="M225 335H260" stroke="#c56a11" stroke-width="4" stroke-dasharray="9 5"/>
</svg>
<figcaption>Vertikal akse: p. Horisontal akse: q. De tre svarte punktene er Nash-likevekter (koordinater i rekkefølgen q, p).</figcaption>
</figure>

**d)** Et skjæringspunkt betyr at begge spillerne samtidig har valgt en beste respons på motspilleren. Hjørnene er rene likevekter; det indre skjæringspunktet innebærer at begge er indifferente og randomiserer. Spillet er Battle of the Sexes.

### Oppgave 3.2 – Etableringsspill (10 poeng)

**a)** Baklengs induksjon:

1. Etter priskrig velger bedrift 1 å bli: −1 > −2 (trekke seg ut).
2. Bedrift 2 forutser dette. Priskrig gir 1, aksept gir 3. Den velger aksept.
3. Bedrift 1 sammenligner 4 ved etablering med 0 ved å stå utenfor. Den etablerer seg.

**b)** Delspillperfekt Nash-likevekt: bedrift 1 = (Etablere, Bli hvis priskrig); bedrift 2 = Akseptere hvis etablering. Utfall (4, 3). Husk å oppgi også handlingen Bli, selv om den ikke nås.

**c)** Trusselen er ikke troverdig. Når bedrift 2 skal velge etter etablering, er 3 ved aksept bedre enn 1 ved priskrig, gitt bedrift 1s rasjonelle respons.

### Oppgave 3.3 – Cournot (25 poeng)

**a)** P = 120 − q₁ − q₂, c = 20. Da er π₁ = (100 − q₁ − q₂)q₁ og π₂ = (100 − q₁ − q₂)q₂.

**b)** Deriver egen profitt med hensyn på eget kvantum. Førsteordensbetingelsene er 100 − 2q₁ − q₂ = 0 og 100 − q₁ − 2q₂ = 0. Andrederivert er −2 for begge.

BR₁(q₂) = maks(0, 50 − q₂/2) og BR₂(q₁) = maks(0, 50 − q₁/2).

**c)** I likevekt er begge på sin beste-responsfunksjon. Løs 2q₁ + q₂ = 100 og q₁ + 2q₂ = 100. Subtraksjon gir q₁ = q₂, og dermed 3q = 100, altså q = 100/3.

**d)** Markedspris P = 120 − 200/3 = 160/3. Hver bedrifts profitt er (160/3 − 20)(100/3) = 10000/9.

| Størrelse | Likevekt |
|---|---:|
| Kvantum per bedrift | 100/3 ≈ 33,33 |
| Totalt kvantum | 200/3 ≈ 66,67 |
| Pris | 160/3 ≈ 53,33 |
| Profitt per bedrift | 10000/9 ≈ 1111,11 |

Intuisjonen er at bedriftene tar den andres kvantum som gitt, men begge må befinne seg på sin beste respons samtidig. Prisen ligger over marginalkostnad.

[Repetér markedsmodellene](../kapittler/kap_03.html) · [Repetér blandede strategier](../kapittler/kap_04.html)
