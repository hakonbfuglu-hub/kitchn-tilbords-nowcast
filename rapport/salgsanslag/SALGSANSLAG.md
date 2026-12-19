# Salgsanslag fra butikklager (sideprosjekt)

Nedre anslag på salg i fysiske butikker: fall i lager per vare og butikk fra én nattkjøring til neste. Påfyll skjuler salg, så bruk tallene som indeks. Holdes utenfor hovedrapporten. Skrus av med `SALGSANSLAG = False` i `scraper/config.py`.

![Salgsanslag](salgsanslag.png)

## Kitchn

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 59% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | FEIL | største dager: ons, tir; man-ons 790,666 mot tor-lør 34,981 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | FEIL | korrelasjon kategorier 0.32, butikker 0.02 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | OK | totalt x31.29; kampanjevarer x32.09, fullpris x1.64 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 6722% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: 582

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-27 | fre | 23.9 | 51 046 | 18.80 | 31 837 | 77% | 153 | 557 / 305 | vare x butikk |
| 2026-11-28 | lør | 23.5 | 44 038 206 | 52612.26 | 17 447 | 100% | 227 | 690 / 130 | vare x butikk |
| 2026-11-29 | søn | 24.1 | 50 220 | 18.69 | 7 437 | 76% | 182 | 622 / 76 | vare x butikk |
| 2026-11-30 | man | 25.4 | 20 403 | 7.99 | 8 127 | 79% | 71 | 648 / 226 | vare x butikk |
| 2026-12-01 | tir | 31.5 | 57 272 | 20.41 | 26 419 | 57% | 259 | 635 / 610 | vare x butikk |
| 2026-12-02 | ons | 29.2 | 27 598 | 7.29 | 18 510 | 75% | 185 | 306 / 279 | vare x butikk |
| 2026-12-03 | tor | 26.5 | 26 783 | 7.13 | 21 656 | 75% | 112 | 195 / 203 | vare x butikk |
| 2026-12-05 | lør | 31.6 | 36 005 | 9.76 | 34 243 | 75% | 162 | 235 / 243 | vare x butikk |
| 2026-12-06 | søn | 23.7 | 32 691 | 8.74 | 6 678 | 76% | 124 | 246 / 225 | vare x butikk |
| 2026-12-07 | man | 25.2 | 21 526 | 6.13 | 11 388 | 77% | 44 | 269 / 558 | vare x butikk |
| 2026-12-09 | ons | 51.4 | 59 530 | 20.38 | 47 043 | 59% | 299 | 695 / 590 | vare x butikk |
| 2026-12-10 | tor | 25.8 | 39 851 | 14.25 | 27 293 | 56% | 200 | 436 / 453 | vare x butikk |
| 2026-12-11 | fre | 25.4 | 42 452 | 15.36 | 28 764 | 65% | 192 | 398 / 536 | vare x butikk |
| 2026-12-12 | lør | 22.7 | 48 356 | 17.75 | 6 794 | 65% | 263 | 291 / 254 | vare x butikk |
| 2026-12-13 | søn | 23.4 | 22 872 | 8.66 | 3 696 | 60% | 57 279 | 422 / 503 | vare x butikk |
| 2026-12-14 | man | 25.3 | 43 713 | 16.34 | 13 236 | 56% | 212 | 544 / 525 | vare x butikk |
| 2026-12-15 | tir | 28.6 | 45 331 | 15.85 | 28 424 | 61% | 200 207 | 491 / 572 | vare x butikk |
| 2026-12-16 | ons | 15.4 | 18 845 | 6.61 | 11 773 | 61% | 800 106 | 132 / 179 | vare x butikk |
| 2026-12-17 | tor | 18.9 | 25 049 | 8.61 | 16 505 | 65% | 85 | 212 / 419 | vare x butikk |
| 2026-12-18 | fre | 23.9 | 45 331 | 15.53 | 28 512 | 64% | 125 | 181 / 483 | vare x butikk |
| 2026-12-18 | fre | 23.8 | 46 325 | 16.43 | 31 204 | 63% | 203 | 119 / 417 | vare x butikk |

## Tilbords

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 53% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | OK | største dager: fre, lør; man-ons 9,622 mot tor-lør 13,406 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | OK | korrelasjon kategorier 0.99, butikker 0.87 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | FEIL | totalt x1.57; kampanjevarer x1.53, fullpris x1.73 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 248% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: ingen

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-27 | fre | 24.0 | 20 465 | 7.08 | 11 047 | 77% | 0 | 576 / 285 | vare x butikk |
| 2026-11-28 | lør | 23.5 | 25 434 | 9.07 | 3 540 | 75% | 0 | 664 / 140 | vare x butikk |
| 2026-11-29 | søn | 24.1 | 17 573 | 6.14 | 1 507 | 75% | 0 | 593 / 78 | vare x butikk |
| 2026-11-30 | man | 25.4 | 8 061 | 2.68 | 2 340 | 79% | 0 | 642 / 239 | vare x butikk |
| 2026-12-01 | tir | 31.5 | 18 190 | 6.55 | 8 483 | 65% | 0 | 624 / 668 | vare x butikk |
| 2026-12-02 | ons | 29.1 | 6 824 | 2.56 | 4 826 | 66% | 0 | 299 / 294 | vare x butikk |
| 2026-12-03 | tor | 26.4 | 6 365 | 2.33 | 14 215 | 64% | 0 | 174 / 152 | vare x butikk |
| 2026-12-05 | lør | 31.7 | 9 001 | 3.19 | 10 990 | 66% | 0 | 206 / 206 | vare x butikk |
| 2026-12-06 | søn | 23.8 | 7 332 | 2.59 | 2 766 | 68% | 0 | 224 / 202 | vare x butikk |
| 2026-12-07 | man | 25.2 | 7 067 | 2.58 | 3 230 | 59% | 0 | 242 / 560 | vare x butikk |
| 2026-12-09 | ons | 51.4 | 23 797 | 7.92 | 18 130 | 64% | 0 | 676 / 553 | vare x butikk |
| 2026-12-10 | tor | 25.8 | 15 586 | 5.23 | 46 261 637 | 65% | 0 | 406 / 444 | vare x butikk |
| 2026-12-11 | fre | 25.3 | 15 417 | 5.38 | 5 844 | 70% | 0 | 357 / 495 | vare x butikk |
| 2026-12-12 | lør | 22.6 | 17 178 | 5.98 | 3 618 | 70% | 0 | 284 / 259 | vare x butikk |
| 2026-12-13 | søn | 23.4 | 8 063 | 2.96 | 3 116 | 62% | 0 | 400 / 501 | vare x butikk |
| 2026-12-14 | man | 25.4 | 1 477 959 | 1759.24 | 5 611 | 1% | 0 | 522 / 460 | vare x butikk |
| 2026-12-15 | tir | 28.5 | 44 805 170 | 53708.35 | 7 547 | 0% | 0 | 437 / 600 | vare x butikk |
| 2026-12-16 | ons | 15.4 | 7 478 | 2.70 | 2 847 | 51% | 0 | 135 / 187 | vare x butikk |
| 2026-12-17 | tor | 18.9 | 8 596 | 3.08 | 3 768 | 52% | 0 | 177 / 400 | vare x butikk |
| 2026-12-18 | fre | 23.9 | 16 940 | 5.93 | 7 733 | 52% | 0 | 174 / 447 | vare x butikk |
| 2026-12-19 | lør | 23.8 | 17 217 | 6.26 | 6 360 | 53% | 0 | 143 / 427 | vare x butikk |

