# The sponsored-article market in Romania, 2025 and 2026

Data, figures and the working paper behind the study **"Piața advertorialelor din România în 2025 și 2026 după datele Articole PSK"**, by Marius Ursei (Articole PSK, December 2026, version 2).

**Study page, with the full text in Romanian: https://articole.psk.ro/blog/studiu-piata-advertorialelor-2026**

*Versiunea în română e mai jos.*

## What this is

A comparison of 15,622 orders for sponsored articles completed on one Romanian marketplace, [Articole PSK](https://articole.psk.ro/), between 1 January and 24 December in 2025 and in 2026, plus a description of the marketplace catalogue (2,117 publications, 9,402 offers) as of 25 December 2026. Articole PSK is run by [PSK Solution](https://psk.ro/), a digital marketing agency founded in 2016.

## Main findings

| | 2026 vs 2025 |
|---|---|
| Orders | −8.6% |
| Total spend | +10.1% |
| Average order value | +21% |
| Index of median prices per publication, in euro (Laspeyres) | +4.4% |
| Share of orders on publications with DR 40 or more | 63.4% to 69.3% |

- Orders fell in 13 of the 19 article topics tracked. The largest declines: beauty and personal care (−45%), industry and agriculture (−40%), automotive (−36%), careers and education (−35%), travel (−33%). Orders rose for real estate (from a small base), gambling (+48%), finance, loans and insurance (+16%) and technology (+10%).
- In every topic, most buyers who had ordered articles on that topic in 2025 ordered fewer in 2026. Without the buyer whose order count changed the most in each topic, 12 of the 13 declines remain declines, while gambling would be −18% and technology −5%.
- Of 210 publications ordered at least three times in each year, almost half kept their median price within 2%, a third raised it by more than 2% and a fifth lowered it by more than 2%. These publications account for 89% of 2025 orders and 87% of 2026 orders.
- Among orders with a known Domain Rating, those on publications below DR 40 fell by 21%, while those on DR 40 or more rose by 2%.
- In the catalogue, each additional point of Ahrefs Domain Rating is associated with a price about 2.2% higher. Moz Domain Authority has negligible explanatory power.
- Between August and December 2026, betting and casino articles were 13.2% of orders and 26.2% of order value. 46.9% of the publications that accept them charge more than for a regular branded article.

## Files

| File | Content |
|---|---|
| `studiu.pdf` | The working paper, in Romanian |
| `summary-en.pdf` | English summary |
| `date/01-pe-luni.csv` | Monthly orders and spend, as indices (2025 monthly average = 100) |
| `date/02-pe-scurt.csv` | Headline changes, 2026 vs 2025, in percent |
| `date/03-trepte-de-pret.csv` | Share of orders in four price bands (quartiles of 2025 prices) |
| `date/04-aceeasi-publicatie.csv` | 210 publications by change in their median price |
| `date/05-comenzi-dupa-dr.csv` | Share of orders by Domain Rating of the publication |
| `date/06-pret-dupa-dr.csv` | Catalogue price index by Domain Rating (catalogue median = 100) |
| `date/07-domenii-sensibile.csv` | Share of publications charging more for restricted industries |
| `date/08-subiectul-articolului.csv` | Orders by article topic: shares, change in orders and in value, and the change without the buyer whose orders changed the most |
| `date/09-categoria-publicatiei.csv` | Orders by main category of the publication, with the same check and a second one without the publication whose orders changed the most |
| `date/10-tipul-articolului.csv` | Orders and order value by article type, August to December 2026 |
| `date/piata-advertorialelor-2025-2026-date.xlsx` | All ten tables in one workbook |
| `grafice/` | The nine figures, as PNG |

Column names and row labels are in Romanian. Decimal separator in the CSV files is a dot. The same files are hosted on the study page.

## Method, in short

- **Orders.** All completed orders for articles; price is the net amount paid by the buyer, in euro, including add-on services. Wallet top-ups and invoice payments, which the platform stores in the same list, are excluded.
- **Publications.** Ordered articles appeared on 534 publications in 2025 and on 637 in 2026. A publication is counted once, however its name is written in the order.
- **Same-publication index.** Median price per publication and year, for publications with at least three orders in each year, weighted by 2025 order counts.
- **Article topic.** Estimated from the words in the address of the published article, with a fixed dictionary of 19 topics; 79% of the 2025 articles and 76% of the 2026 articles could be assigned.
- **Catalogue.** List prices on 25 December 2026. The base price of a publication is its cheapest branded-article offer. DR and DA are the values listed in the catalogue on that date, also used for 2025 orders.
- **What is published.** Percentages and indices only. No amounts, no buyer names, no publication names.

## Changes from version 1

Version 1 was in this repository for a few hours on 26 December 2026. Version 2 corrects it in two places and adds the breakdown by topic.

1. **Each publication is counted once.** Version 1 counted report rows, and some publications appeared on two rows because their name had been saved in two spellings. This changes the number of publications with orders (534 and 637, not 535 and 662), the same-publication index (210 publications and +4.4%, not 205 and +4.0%) and the comparison of new and discontinued publications: publications first ordered in 2026 have an average order value 46% below the year's average, not above it as version 1 stated.
2. **Records that are not article orders are excluded.** Thirteen wallet top-ups and invoice payments were removed from 2026. The base is 15,622 orders, not 15,635; orders fell by 8.6% (not 8.5%) and total spend rose by 10.1% (not 10.8%).
3. **New:** orders by article topic, by publication category and by article type (tables 08 to 10, figures 8 and 9).

## Licence and citation

Text, figures and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite as in `CITATION.cff`:

> Ursei, M. (2026). *Piața advertorialelor din România în 2025 și 2026 după datele Articole PSK.* Articole PSK. https://articole.psk.ro/blog/studiu-piata-advertorialelor-2026

---

# Piața advertorialelor din România în 2025 și 2026

Datele, graficele și lucrarea din spatele studiului făcut de Marius Ursei (Articole PSK) în decembrie 2026, versiunea 2.

**Pagina studiului, cu textul întreg: https://articole.psk.ro/blog/studiu-piata-advertorialelor-2026**

## Ce e aici

Am comparat 15.622 de comenzi de articole plătite finalizate pe platforma [Articole PSK](https://articole.psk.ro/) între 1 ianuarie și 24 decembrie, în 2025 și în 2026, și am descris catalogul platformei din 25 decembrie 2026. Articole PSK aparține [PSK Solution](https://psk.ro/), agenție de marketing digital înființată în 2016.

## Ce a ieșit

- Comenzile au scăzut cu 8,6%, iar valoarea lor totală a crescut cu 10,1%.
- Valoarea medie a unei comenzi a crescut cu 21%. Indicele prețurilor mediane pe publicație a crescut cu 4,4% în euro.
- Comenzile au scăzut în 13 dintre cele 19 subiecte urmărite, cel mai mult la frumusețe și îngrijire (−45%), industrie și agricultură (−40%), auto (−36%) și turism (−33%). Au crescut comenzile de articole despre jocuri de noroc (+48%), finanțe, credite și asigurări (+16%) și tehnologie (+10%).
- La aproape jumătate dintre cele 210 publicații comandate de cel puțin trei ori în fiecare an, prețul median a variat cu cel mult 2%. La o treime a crescut cu peste 2%, iar la o cincime a scăzut cu peste 2%.
- Dintre comenzile cu DR cunoscut, cele pe publicații cu DR sub 40 au scăzut cu 21%, iar cele pe publicații cu DR de cel puțin 40 au crescut cu 2%.
- În catalog, un punct de DR în plus se asociază cu un preț cu aproximativ 2,2% mai mare. Scorul DA are o putere explicativă neglijabilă.
- Din august până în decembrie 2026, articolele pentru pariuri și cazinouri au fost 13,2% din comenzi și 26,2% din valoarea lor.

## Fișiere

Lucrarea e în `studiu.pdf`, rezumatul în engleză în `summary-en.pdf`, tabelele în dosarul `date`, iar graficele în dosarul `grafice`. Aceleași fișiere sunt și pe pagina studiului. Publicăm doar procente și indici, fără sume și fără nume.

## Ce s-a schimbat față de versiunea 1

Versiunea 1 a stat aici câteva ore, pe 26 decembrie 2026. Versiunea 2 o îndreaptă în două locuri și adaugă nișele.

1. Fiecare publicație e numărată o singură dată. În versiunea 1, unele publicații apăreau de două ori, fiindcă numele lor era scris în două feluri. Se schimbă numărul publicațiilor cu comenzi (534 și 637, nu 535 și 662), indicele pe aceeași publicație (210 publicații și +4,4%, nu 205 și +4,0%) și comparația cu publicațiile noi: cele intrate în comenzi în 2026 au o valoare medie a comenzii cu 46% sub media anului, nu peste ea.
2. Alimentările de portofel și plățile de facturi nu mai intră în numărătoare. Baza e de 15.622 de comenzi, nu de 15.635. Comenzile au scăzut cu 8,6% (nu cu 8,5%), iar valoarea lor a crescut cu 10,1% (nu cu 10,8%).
3. Nou: comenzile după subiectul articolului, după categoria publicației și după tipul articolului.

## Licență

Textul, graficele și datele: CC BY 4.0.
