# Salgsanslag fra butikklager (sideprosjekt)

Nedre anslag på salg i fysiske butikker: fall i lager per vare og butikk fra én nattkjøring til neste. Påfyll skjuler salg, så bruk tallene som indeks. Holdes utenfor hovedrapporten. Skrus av med `SALGSANSLAG = False` i `scraper/config.py`.

![Salgsanslag](salgsanslag.png)

## Kitchn

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 86% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | FEIL | største dager: ons, tir; man-ons 790,754 mot tor-lør 35,155 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | FEIL | korrelasjon kategorier 0.32, butikker 0.02 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | OK | totalt x31.28; kampanjevarer x32.08, fullpris x1.64 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 6724% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: ingen

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-28 | lør | 23.5 | 44 038 433 | 52612.35 | 17 454 | 100% | 0 | 690 / 130 | vare x butikk |
| 2026-11-29 | søn | 24.1 | 50 402 | 18.76 | 7 438 | 76% | 0 | 622 / 76 | vare x butikk |
| 2026-11-30 | man | 25.4 | 20 474 | 8.02 | 8 130 | 79% | 0 | 648 / 226 | vare x butikk |
| 2026-12-01 | tir | 31.5 | 57 531 | 20.50 | 26 475 | 57% | 0 | 635 / 610 | vare x butikk |
| 2026-12-02 | ons | 29.2 | 27 783 | 7.35 | 18 526 | 75% | 0 | 306 / 279 | vare x butikk |
| 2026-12-03 | tor | 26.5 | 26 895 | 7.16 | 21 854 | 75% | 0 | 195 / 203 | vare x butikk |
| 2026-12-05 | lør | 31.6 | 36 167 | 9.81 | 34 346 | 75% | 0 | 235 / 243 | vare x butikk |
| 2026-12-06 | søn | 23.7 | 32 815 | 8.77 | 6 679 | 76% | 0 | 246 / 225 | vare x butikk |
| 2026-12-07 | man | 25.2 | 21 570 | 6.15 | 11 390 | 77% | 0 | 269 / 558 | vare x butikk |
| 2026-12-09 | ons | 51.4 | 59 829 | 20.48 | 47 112 | 59% | 0 | 695 / 590 | vare x butikk |
| 2026-12-10 | tor | 25.8 | 40 051 | 14.31 | 27 307 | 56% | 0 | 436 / 453 | vare x butikk |
| 2026-12-11 | fre | 25.4 | 42 644 | 15.42 | 28 935 | 65% | 0 | 398 / 536 | vare x butikk |
| 2026-12-12 | lør | 22.7 | 48 619 | 17.83 | 6 798 | 65% | 0 | 291 / 254 | vare x butikk |
| 2026-12-13 | søn | 23.4 | 80 151 | 25.79 | 3 697 | 17% | 0 | 422 / 503 | vare x butikk |
| 2026-12-14 | man | 25.3 | 43 925 | 16.42 | 13 236 | 56% | 0 | 544 / 525 | vare x butikk |
| 2026-12-15 | tir | 28.6 | 245 538 | 75.72 | 28 445 | 11% | 0 | 491 / 572 | vare x butikk |
| 2026-12-16 | ons | 15.4 | 818 951 | 245.85 | 11 778 | 1% | 0 | 132 / 179 | vare x butikk |
| 2026-12-17 | tor | 18.9 | 25 134 | 8.63 | 16 508 | 65% | 0 | 212 / 419 | vare x butikk |
| 2026-12-18 | fre | 23.9 | 45 456 | 15.58 | 28 527 | 64% | 0 | 181 / 483 | vare x butikk |
| 2026-12-18 | fre | 23.8 | 46 528 | 16.50 | 31 219 | 63% | 0 | 119 / 417 | vare x butikk |
| 2026-12-19 | lør | 24.1 | 56 366 | 20.26 | 17 315 | 62% | 0 | 124 / 211 | vare x butikk |

## Tilbords

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 67% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | OK | største dager: fre, lør; man-ons 9,622 mot tor-lør 13,406 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | OK | korrelasjon kategorier 0.99, butikker 0.87 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | FEIL | totalt x1.57; kampanjevarer x1.53, fullpris x1.73 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 248% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: ingen

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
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
| 2026-12-20 | søn | 24.1 | 18 810 | 6.67 | 2 378 | 54% | 0 | 138 / 175 | vare x butikk |

