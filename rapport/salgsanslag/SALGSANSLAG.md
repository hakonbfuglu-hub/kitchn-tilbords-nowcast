# Salgsanslag fra butikklager (sideprosjekt)

Nedre anslag på salg i fysiske butikker: fall i lager per vare og butikk fra én nattkjøring til neste. Påfyll skjuler salg, så bruk tallene som indeks. Holdes utenfor hovedrapporten. Skrus av med `SALGSANSLAG = False` i `scraper/config.py`.

![Salgsanslag](salgsanslag.png)

## Kitchn

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 68% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | FEIL | største dager: ons, tir; man-ons 790,666 mot tor-lør 34,981 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | FEIL | korrelasjon kategorier 0.32, butikker 0.02 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | OK | totalt x31.29; kampanjevarer x32.09, fullpris x1.64 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 6722% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: 582

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-16 | man | 23.8 | 25 578 | 8.62 | 46 260 607 | 77% | 92 | 273 / 256 | vare x butikk |
| 2026-11-17 | tir | 24.0 | 2 297 960 | 2727.35 | 18 472 | 100% | 93 | 263 / 149 | vare x butikk |
| 2026-11-18 | ons | 24.0 | 48 461 | 19.54 | 25 384 | 88% | 77 | 218 / 120 | vare x butikk |
| 2026-11-19 | tor | 23.9 | 32 121 | 11.04 | 28 335 | 77% | 207 | 261 / 217 | vare x butikk |
| 2026-11-20 | fre | 24.0 | 35 821 | 12.26 | 24 260 | 77% | 185 | 290 / 121 | vare x butikk |
| 2026-11-21 | lør | 24.0 | 43 087 | 15.18 | 8 697 | 76% | 192 | 292 / 151 | vare x butikk |
| 2026-11-22 | søn | 24.1 | 5 157 | 1.98 | 3 102 | 81% | 7 | 371 / 42 | vare x butikk |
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

## Tilbords

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 62% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | OK | største dager: fre, lør; man-ons 9,622 mot tor-lør 13,406 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | OK | korrelasjon kategorier 0.99, butikker 0.87 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | FEIL | totalt x1.57; kampanjevarer x1.53, fullpris x1.73 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 248% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: ingen

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-16 | man | 23.8 | 9 661 | 3.05 | 5 149 | 79% | 0 | 292 / 314 | vare x butikk |
| 2026-11-17 | tir | 24.0 | 9 850 | 3.09 | 6 830 | 78% | 0 | 289 / 246 | vare x butikk |
| 2026-11-18 | ons | 24.0 | 9 356 | 2.91 | 6 590 | 78% | 0 | 238 / 151 | vare x butikk |
| 2026-11-19 | tor | 23.9 | 10 863 | 3.69 | 7 274 | 78% | 0 | 291 / 248 | vare x butikk |
| 2026-11-20 | fre | 24.0 | 13 963 | 4.65 | 5 904 | 77% | 0 | 314 / 157 | vare x butikk |
| 2026-11-21 | lør | 24.0 | 15 777 | 5.42 | 707 | 77% | 0 | 321 / 176 | vare x butikk |
| 2026-11-22 | søn | 24.1 | 2 969 | 1.08 | 1 647 | 81% | 0 | 388 / 78 | vare x butikk |
| 2026-11-24 | tir | 33.3 | 19 401 | 6.64 | 15 280 | 77% | 0 | 467 / 242 | vare x butikk |
| 2026-11-25 | ons | 22.8 | 11 513 | 3.94 | 5 691 | 77% | 0 | 328 / 287 | vare x butikk |
| 2026-11-26 | tor | 23.8 | 14 895 | 5.10 | 8 427 | 76% | 0 | 374 / 261 | vare x butikk |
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

