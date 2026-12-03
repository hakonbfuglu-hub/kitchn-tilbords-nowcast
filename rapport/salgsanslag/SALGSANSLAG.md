# Salgsanslag fra butikklager (sideprosjekt)

Nedre anslag på salg i fysiske butikker: fall i lager per vare og butikk fra én nattkjøring til neste. Påfyll skjuler salg, så bruk tallene som indeks. Holdes utenfor hovedrapporten. Skrus av med `SALGSANSLAG = False` i `scraper/config.py`.

![Salgsanslag](salgsanslag.png)

## Kitchn

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 55% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | FEIL | største dager: ons, tir; man-ons 790,666 mot tor-lør 34,981 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | FEIL | korrelasjon kategorier 0.32, butikker 0.02 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | OK | totalt x31.29; kampanjevarer x32.09, fullpris x1.64 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 6722% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: 582

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-11 | ons | 24.0 | 6 370 | 2.08 | 26 662 | 56% | – | 83 / 107 | sum per vare (grov) |
| 2026-11-12 | tor | 24.0 | 28 445 | 9.87 | 21 486 | 77% | 93 | 293 / 262 | vare x butikk |
| 2026-11-13 | fre | 23.9 | 31 920 | 10.78 | 17 217 | 77% | 167 | 214 / 160 | vare x butikk |
| 2026-11-14 | lør | 24.1 | 38 490 | 13.20 | 7 096 | 77% | 202 | 224 / 111 | vare x butikk |
| 2026-11-15 | søn | 24.2 | 4 034 | 1.44 | 2 254 | 80% | 22 | 228 / 203 | vare x butikk |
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

## Tilbords

**Vurdering: STØY: anbefaler å skru av (config.SALGSANSLAG = False)**

| Kontroll | Status | Resultat | Krav |
|---|---|---|---|
| 1 Søndag nær null | FEIL | søndag = 59% av en vanlig dag | søndag < 25 % av median hverdag |
| 2 Ukemønster | OK | største dager: fre, lør; man-ons 9,622 mot tor-lør 13,406 enheter | lørdag blant de to største; man-ons lavere enn tor-lør |
| 3 Stabil fordeling | OK | korrelasjon kategorier 0.99, butikker 0.87 | kategorier ≥ 0,85 og butikker ≥ 0,80 (første mot andre halvdel før Black Week) |
| 4 Black Week-løft | FEIL | totalt x1.57; kampanjevarer x1.53, fullpris x1.73 | totalt > 1,3x ukene før, og større løft på kampanjevarer enn fullpris |
| 5 Nivå | FEIL | anslaget x 365 = 248% av årsomsetningen i butikk | 20-150 % (nedre anslag; november er ikke en snittmåned) |

Oppdatering av lagertall: Løpende: lageret endrer seg i løpet av dagen

Sentrallager holdt utenfor: ingen

| Salgsdag | Dag | Timer | Solgt, enheter | Mill. kr (medlem, inkl. mva) | Påfyll | Andel salg kampanje | Sentrallager ut | Nett: gikk tom / tilbake | Metode |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 2026-11-11 | ons | 24.0 | 2 533 | 0.80 | 18 752 | 63% | – | 114 / 150 | sum per vare (grov) |
| 2026-11-12 | tor | 24.0 | 12 869 | 4.10 | 5 641 | 82% | 0 | 322 / 390 | vare x butikk |
| 2026-11-13 | fre | 23.9 | 12 536 | 4.14 | 4 368 | 78% | 0 | 241 / 188 | vare x butikk |
| 2026-11-14 | lør | 24.1 | 14 427 | 4.70 | 785 | 78% | 0 | 220 / 113 | vare x butikk |
| 2026-11-15 | søn | 24.2 | 1 905 | 0.63 | 923 | 82% | 0 | 257 / 242 | vare x butikk |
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

