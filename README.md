# Hra — pracovní plán

Příběhová závodní hra inspirovaná deskovými hrami a arénou ve stylu Hladových her. Tento dokument průběžně doplňujeme podle toho, jak společně ujasňujeme pravidla.

## Základní představa

Hráči se ocitnou v aréně a postupují po cestě. Každý se snaží zvládnout překážky a přežít až do cíle. Vyhrává první hráč, který dorazí; v příběhu ostatní účastníci Hladových her zemřou.

## Pracovní pravidla

- Na úvodní obrazovce je text „Vítejte v Hunger Games“ a tlačítko „Začít hru“.
- Hráči zvolí počet účastníků od 2 do 6; hra potom nabídne odpovídající políčka pro zadání jmen.
- Po potvrzení jmen začne příběhový úvod: „Byli jste vybráni do Hladových her. Přečtěte si svoje vlastnosti.“
- Úvod příběhu oznámí, že byli vybráni do Hladových her.
- První verze bude mít **jedno společné zařízení**, které si hráči předávají.
- Každému hráči se postupně náhodně vylosuje počáteční vlastnost z připravené sady, v pořadí od posledního hráče k hráči 1 (například při 6 hráčích: 6 → 5 → 4 → 3 → 2 → 1).
- Každá vlastnost hráče provází hrou a může ovlivnit příběh nebo herní výhody/nevýhody. Příklady: náskok při útěku; samota bez spojenců.
- Po vlastnostech se představí lesní aréna krátkou animací a textem „Ať vás provází štěstěna“. Hráči přejdou na startovní políčko; odpočet 3, 2, 1, teď spustí hru, první hraje hráč 1.
- Hráči se střídají. Ve svém tahu stisknou tlačítko „Hodit kostkou“; čísla 1–6 probliknou a jedno se náhodně vylosuje. Figurka postoupí o daný počet políček a hra zobrazí událost cílového políčka.
- Pokud by hod hráče posunul za cílové políčko, figurka zůstane stát a tah přejde dalšímu hráči. Hra krátce vysvětlí, že k dosažení cíle je potřeba přesný hod.
- Každé políčko má vlastní obsah: úkol, odměnu, postih, příběhovou událost nebo klid. Políčka mohou sdílet některé následky, ale nemají se opakovat podle jednoho pevného vzorce.
- U úkolu hráč poctivě zvolí **Splnil** nebo **Nesplnil**. Kartička/políčko určuje následek; po splnění hráč zůstane stát, pokud text neurčí odměnu. Při nesplnění platí trest uvedený u události.
- Některé události mohou zapojit jiného hráče: například pronásledovanému může jiný hráč nabídnout pomoc nebo odmítnutí; příběh se podle volby větví.

## První aréna: lesní

První prototyp se zaměří na jednu propracovanou lesní arénu. Inspirací je lesní prostředí z prvního filmu Hunger Games; chceme zahrnout:

- hustý les,
- řeku,
- hory,
- nebezpečná zvířata.

Konkrétní vizuální podobu digitální cesty a rozložení políček domyslíme později. Další arény, například ledová, mohou přijít v dalších verzích a budou mít vlastní překážky a události.

## Návrh postupu hry

1. Zadat počet hráčů a jména.
2. Vyprávět úvod o výběru do Hladových her a určit arénu.
3. Náhodně vylosovat vlastnosti postupně od posledního hráče k hráči 1.
4. Spustit hru; první hraje hráč 1.
5. Hráč stiskne tlačítko hodu, vylosuje se číslo 1–6, figurka postoupí a vyřeší se událost; pro vstup do cíle je nutný přesný hod.
6. Pokračovat tahy v pořadí hráčů, dokud někdo nedojde do cíle.
7. Oznámit vítěze a příběhový konec.

## První zkušební verze

Webový prototyp je v souboru [`index.html`](index.html). Stáhni/otevři soubor v prohlížeči nebo zapni GitHub Pages pro repo, aby šel hrát jako web.

Prototyp zatím obsahuje: úvodní obrazovku, zadání 2–6 jmen, krátký příběhový úvod a lesní arénu, společnou herní cestu, střídání tahů, animovaný náhodný hod 1–6, přesný hod do cíle a obrazovku vítěze. Konkrétní vlastnosti, políčkové úkoly, odměny a tresty zatím nejsou implementované; doplníme je při společném ladění.

## Plán práce

| Krok | Práce | Stav | Kontrola |
|---|---|---|---|
| 1 | Ujasnit základní pravidla, začátek, tah a konec hry | Probíhá | Lze popsat a odehrát jeden tah bez domýšlení? |
| 2 | Vymezit rozsah první verze | Probíhá | Jedno zařízení; jedna lesní aréna; určit, zda jsou vlastnosti součástí prototypu |
| 3 | Navrhnout sadu vlastností a herní smyčku | Čeká | Jsou vlastnosti srozumitelné a férové? |
| 4 | Navrhnout mapu/cestu a události lesní arény | Čeká | Má cesta pestré, tematické a hratelné události? |
| 5 | Vybrat technickou podobu a připravit prototyp | Hotovo – první HTML prototyp v `index.html` | Spustí se v prohlížeči a dovolí dohrát partii? |
| 6 | Otestovat prototyp, upravit pravidla a připravit první prompt | Čeká | Jsou hlavní pravidla ověřená a prompt má jasný cíl? |

## Otevřené otázky

- Jaké počáteční vlastnosti a události přidáme do další verze?
- Jak přesně fungují vynechaná kola, posuny a případná smrt/vyřazení před cílem?
- Jak se ostatní zapojí do žádosti o pomoc: všichni u společného zařízení, nebo jen konkrétní hráč?
- Jaká bude stylová podoba příběhu a obrazovek?

## Nejbližší brainstorm

Navrhnout lesní arénu jako sadu konkrétních událostí. Začneme několika oblastmi (hustý les, řeka, hory, zvířata) a pro každou vymyslíme políčka s příběhem, volbou, úkolem a jasným následkem. Výtvarný návrh cesty necháme otevřený.
