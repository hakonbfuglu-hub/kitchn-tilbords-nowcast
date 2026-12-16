# Salgsanslag fra butikklager (sideprosjekt)

Nedre anslag på salg i fysiske butikker: fall i lager per vare og butikk fra én nattkjøring til neste. Påfyll skjuler salg, så bruk tallene som indeks. Holdes utenfor hovedrapporten. Skrus av med `SALGSANSLAG = False` i `scraper/config.py`.

![Salgsanslag](salgsanslag.png)

## Kitchn

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 62% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | FEIL | største dager: ons, tir; man-ons 790,666 mot tor-lør 34,981 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | FEIL | korrelasjon kategorier 0.32, butikker 0.02 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | OK | totalt x31.29; kampanjevarer x32.09, fullpris x1.64 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 6722% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: 582

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-24 | tir | 33.3 | 47 636 | 16.76 | 35 917 | 75% | 168 | 474 / 252 | vare x butikk |
| 2026-11-25 | ons | 22.8 | 29 765 | 10.54 | 25 907 | 76% | 94 | 366 / 307 | vare x butikk |
| 2026-11-26 | tor | 23.8 | 35 974 | 12.75 | 27 319 | 75% | 165 | 378 / 281 | vare x butikk |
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

## Tilbords

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 57% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | OK | største dager: fre, lør; man-ons 9,494 mot tor-lør 13,210 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | OK | korrelasjon kategorier 0.99, butikker 0.86 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | FEIL | totalt x1.57; kampanjevarer x1.53, fullpris x1.73 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 244% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: 758

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-24 | tir | 33.3 | 19 142 | 6.55 | 15 028 | 77% | 259 | 467 / 242 | vare x butikk |
| 2026-11-25 | ons | 22.8 | 11 384 | 3.89 | 5 689 | 77% | 129 | 328 / 287 | vare x butikk |
| 2026-11-26 | tor | 23.8 | 14 700 | 5.03 | 8 379 | 76% | 195 | 374 / 261 | vare x butikk |
| 2026-11-27 | fre | 24.0 | 20 152 | 6.97 | 11 036 | 77% | 313 | 576 / 285 | vare x butikk |
| 2026-11-28 | lør | 23.5 | 25 082 | 8.94 | 3 536 | 75% | 352 | 664 / 140 | vare x butikk |
| 2026-11-29 | søn | 24.1 | 17 379 | 6.08 | 1 501 | 75% | 194 | 593 / 78 | vare x butikk |
| 2026-11-30 | man | 25.4 | 7 951 | 2.64 | 2 328 | 79% | 110 | 642 / 239 | vare x butikk |
| 2026-12-01 | tir | 31.5 | 17 855 | 6.43 | 8 389 | 65% | 335 | 624 / 668 | vare x butikk |
| 2026-12-02 | ons | 29.1 | 6 757 | 2.53 | 4 818 | 66% | 67 | 299 / 294 | vare x butikk |
| 2026-12-03 | tor | 26.4 | 6 292 | 2.30 | 14 212 | 64% | 73 | 174 / 152 | vare x butikk |
| 2026-12-05 | lør | 31.7 | 8 872 | 3.15 | 10 671 | 66% | 129 | 206 / 206 | vare x butikk |
| 2026-12-06 | søn | 23.8 | 7 268 | 2.57 | 2 766 | 69% | 64 | 224 / 202 | vare x butikk |
| 2026-12-07 | man | 25.2 | 7 019 | 2.56 | 3 230 | 59% | 48 | 242 / 560 | vare x butikk |
| 2026-12-09 | ons | 51.4 | 23 398 | 7.80 | 18 123 | 64% | 399 | 676 / 553 | vare x butikk |
| 2026-12-10 | tor | 25.8 | 15 425 | 5.17 | 9 193 | 65% | 161 | 406 / 444 | vare x butikk |
| 2026-12-11 | fre | 25.3 | 15 101 | 5.28 | 5 841 | 70% | 316 | 357 / 495 | vare x butikk |
| 2026-12-12 | lør | 22.6 | 16 942 | 5.90 | 3 613 | 70% | 236 | 284 / 259 | vare x butikk |
| 2026-12-13 | søn | 23.4 | 7 994 | 2.93 | 3 116 | 62% | 69 | 400 / 501 | vare x butikk |
| 2026-12-14 | man | 25.4 | 15 213 | 5.59 | 5 605 | 54% | 1 462 746 | 522 / 460 | vare x butikk |
| 2026-12-15 | tir | 28.5 | 15 127 | 5.30 | 7 485 | 62% | 44 790 043 | 437 / 600 | vare x butikk |
| 2026-12-16 | ons | 15.4 | 7 371 | 2.66 | 2 844 | 51% | 107 | 135 / 187 | vare x butikk |

