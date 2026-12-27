{% include navbar.html %}
{% include top-box.html %}

# Løsningsforslag – ordinær eksamen våren 2026

[Åpne oppgavesettet (PDF)](sok-1302-eksamen-2026-vaar.pdf) · [Tilbake til eksamensoversikten](../Eksamen.html)

Dette er et studentrettet løsningsforslag til 2026-settet, ikke en ny sensorveiledning. Forsøk først å løse oppgavene selv. Alternative korrekte fremgangsmåter er mulige.
## Del 1: Flervalgsoppgaver

| Nr. | Svar | Begrunnelse |
|---:|:---:|---|
| 1 | B | Utfallet avhenger av både egne og andres valg. |
| 2 | A | Strategien er en fullstendig handlingsplan; en handling er ett valg. |
| 3 | C | En strategiprofil angir én strategi for hver spiller. |
| 4 | D | Payoff representerer preferanser over utfall, ikke nødvendigvis penger. |
| 5 | B | Tit-for-tat starter med samarbeid og kopierer motspillerens forrige valg. |
| 6 | A | I standard Bertrand-modell med homogene varer, like kostnader og tilstrekkelig kapasitet blir pris lik marginalkostnad. |
| 7 | C | En ren strategi velges med sikkerhet. |
| 8 | B | En annen strategi gir strengt høyere payoff for alle motspillerens valg. |
| 9 | A | Strategien gir minst like høy payoff som alternativene, og strengt høyere i noen tilfeller. |
| 10 | B | Individuell rasjonalitet kan gi et utfall som er dårligere for begge. |
| 11 | C | Stag Hunt illustrerer koordinering, tillit og risiko. |
| 12 | A | Begge ønsker at den andre skal vike, men begge ønsker å unngå kollisjon. |
| 13 | B | Begge ønsker koordinering, men har ulike foretrukne koordinerte utfall. |
| 14 | C | En blandet strategi er en sannsynlighetsfordeling over rene strategier. |
| 15 | A | Ved simultane valg observeres ikke den andres aktuelle handling; i det sekvensielle eksemplet velges det etter tur. |
| 16 | B | Beste-responsfunksjoner brukes blant annet for kontinuerlige kvantum og blandingssannsynligheter. |
| 17 | A | Baklengs induksjon starter med de siste beslutningsnodene. |
| 18 | C | Stackelberg-lederen velger og binder kvantum før følgeren. |
| 19 | B | Ved kjent endelig horisont og standard fangens dilemma med unik engangslikevekt gir baklengs induksjon avvik i alle perioder. |
| 20 | A | En høy diskonteringsfaktor gir framtidig nytte større vekt. |

## Del 2: Definisjonsspørsmål

**1. Nash-likevekt.** En strategiprofil der hver spillers strategi er en beste respons på de øvriges strategier. Ingen kan oppnå strengt høyere payoff ved ensidig avvik gitt de andres strategier. «Ingen angrer» uttrykker denne egenskapen, ikke at utfallet nødvendigvis er effektivt, rettferdig eller optimalt for fellesskapet. Indifferens er mulig.

**2. Blandede strategier.** En sannsynlighetsfordeling over spillerens rene strategier. Når ingen ren strategiprofil er stabil, kan randomisering skape likevekt. I en blandet likevekt må alle rene strategier som brukes med positiv sannsynlighet gi samme maksimale forventede payoff. Motspillerens blanding bestemmer indifferensbetingelsen.

**3. Fangens dilemma.** Hver spiller har en strengt dominant strategi om å avvike. Gjensidig avvik er derfor Nash-likevekten, men gjensidig samarbeid gir begge høyere payoff. Konflikten er mellom individuell rasjonalitet og et bedre kollektivt utfall.

## Del 3: Problemløsningsoppgaver

### Oppgave 3.1 – Klassiske spill (20 poeng)

#### Spill A

| Spiller 1 / Spiller 2 | K1 | K2 |
|---|---:|---:|
| R1 | (5, 0) | (2, 2) |
| R2 | (4, 4) | (1, 6) |

- Spiller 1: mot K1 velges R1 (5 > 4); mot K2 velges R1 (2 > 1). R1 dominerer R2 strengt.
- Spiller 2: mot R1 velges K2 (2 > 0); mot R2 velges K2 (6 > 4). K2 dominerer K1 strengt.

**Eneste Nash-likevekt: (R1, K2), med payoff (2, 2).**

Ingen ikke-degenerert blandet likevekt finnes: strengt dominerte strategier får null sannsynlighet. Det er ikke nok å vise til at spillet har en ren likevekt; andre spill kan ha både rene og blandede likevekter.

Spillet er **fangens dilemma**. Gjensidig samarbeid (R2, K1) gir (4, 4), som er bedre for begge enn likevekten (2, 2). Hver spiller har likevel insentiv til å avvike ensidig fra samarbeidet.

#### Spill B

| Spiller 1 / Spiller 2 | Left | Right |
|---|---:|---:|
| Up | (0, 0) | (2, 7) |
| Down | (5, 4) | (0, 0) |

Beste responser: Spiller 1 velger Down mot Left (5 > 0) og Up mot Right (2 > 0). Spiller 2 velger Right mot Up (7 > 0) og Left mot Down (4 > 0).

**Rene Nash-likevekter:** (Down, Left) med (5, 4) og (Up, Right) med (2, 7).

Sett p = Pr(Up) og q = Pr(Left).

- Spiller 1: U(Up) = 2(1 − q), U(Down) = 5q. Indifferens gir 2 − 2q = 5q, altså q = 2/7.
- Spiller 2: U(Left) = 4(1 − p), U(Right) = 7p. Indifferens gir 4 − 4p = 7p, altså p = 4/11.

**Blandet Nash-likevekt:** p = 4/11, q = 2/7. Sannsynlighetene for Down og Right er henholdsvis 7/11 og 5/7.

Spillet er en variant av **Battle of the Sexes**: spiller 1 foretrekker (Down, Left), mens spiller 2 foretrekker (Up, Right). Begge ønsker koordinering på én av disse to likevektene; etikettene på radene og kolonnene endrer ikke den strategiske strukturen.

### Oppgave 3.2 – Etableringsspill (15 poeng)

**a)** Start med den etablerte bedriften. Etter etablering gir handelskrig −2, mens aksept gir 5. Den velger aksept. Nykommeren forutser dette: etablering gir 5, mens å stå utenfor gir 0. Den etablerer seg.

**b)** Delspillperfekt Nash-likevekt: (Etablere, Akseptere dersom etablering). Likevektsutfallet gir (5, 5).

**c)** Handelskrig er en ikke-troverdig trussel, fordi den etablerte bedriften selv vil foretrekke aksept når beslutningen faktisk skal tas.

**d)** Vanlig Nash-likevekt krever beste responser gitt hele strategiprofilen. Også (Ikke etablere, Handelskrig) er en Nash-likevekt i normalformen: nykommeren vil ikke etablere seg dersom krig følger, og den etablerte bedriftens hypotetiske handling endrer ikke den realiserte payoffen 10. Men handelskrig er ikke optimalt i delspillet etter etablering, så denne likevekten er ikke delspillperfekt. Delspillperfekthet krever Nash-likevekt i hvert delspill.

### Oppgave 3.3 – Stackelberg (25 poeng)

**a)** P = 100 − q₁ − q₂, c = 20. Profittfunksjonene er:

- π₁ = (80 − q₁ − q₂)q₁
- π₂ = (80 − q₁ − q₂)q₂

**b)** Følgeren behandler lederens kvantum som gitt. Deriver π₂ med hensyn på q₂: 80 − q₁ − 2q₂ = 0. Andrederivert er −2. Dermed er

**BR₂(q₁) = maks(0, 40 − q₁/2).**

**c)** Lederen forutser responsen. Når q₁ ligger mellom 0 og 80:

π₁(q₁) = (80 − q₁ − (40 − q₁/2))q₁ = 40q₁ − q₁²/2.

**d)** Førsteordensbetingelsen 40 − q₁ = 0 gir q₁ = 40, et maksimum (andrederivert −1). Med q₁ ≥ 80 velger følgeren null og lederen får ikke positiv profitt, så det indre maksimumet er også globalt.

| Størrelse | Likevekt |
|---|---:|
| Lederens kvantum q₁ | 40 |
| Følgerens kvantum q₂ | 20 |
| Totalt kvantum Q | 60 |
| Pris P | 40 |
| Profitt leder | 800 |
| Profitt følger | 400 |

**e)** Lederen handler først, og valget er observerbart og bindende. Ved å forutse følgerens beste respons kan lederen strategisk velge et større kvantum. I denne modellen får lederen høyere profitt enn under simultan Cournot-konkurranse. Det er nettopp bindingen og timingen som skaper fordelen.

[Repetér markedsmodellene](../kapittler/kap_03.html) · [Repetér sekvensielle spill](../kapittler/kap_05.html)
