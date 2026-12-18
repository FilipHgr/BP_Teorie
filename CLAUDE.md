# CLAUDE.md – Bakalářská práce (teoretická část)

## O práci
- **Název:** Analýza a srovnání architektur REST, GraphQL a gRPC z hlediska výkonu a bezpečnosti
- **Cíl:** srovnat REST, GraphQL a gRPC po stránce architektury, výkonu (latence, propustnost, velikost dat, CPU/RAM) a bezpečnosti a vyvodit doporučení, kdy který protokol použít.
- **Osnova:** `Strktura.md`. Pracujeme pouze na teoretické části (Část A, kap. 1–6); Část B zatím neřešíme. Při psaní se drž osnovy, změny nejdřív navrhni.

## Repozitář a build
- Text práce: `kidiplom.tex` (šablona KIdiplom katedry).
- **Needitovat** soubory šablony: `kidiplom.cls`, `kibase.sty`, `*.bbx`, `*.cbx`, `*.lbx`, `graphics/`.
- Překlad: `./build.sh` (Linux/macOS) nebo `./build.ps1` (Windows) – spouští Docker s TeX Live 2023 a `make kidiplom` (pdflatex → biber → makeglossaries → makeindex → pdflatex).
- Po úpravách ověř, že se dokument přeloží bez chyb a bez nedefinovaných citací/odkazů.
- Zdrojové PDF a odkazy jsou ve `Zdroje/` (podsložky podle kapitol). Velké binární soubory necommituj zbytečně.

## Jazyk a styl
- Komunikace se mnou i text práce: **česky**.
- Odborný, věcný styl; neosobní formulace nebo 1. osoba množného čísla („v této kapitole popíšeme…“). Žádný marketingový tón.
- Anglický termín uveď při prvním výskytu v závorce, např. „nadměrné načítání (over-fetching)“; dál používej konzistentně jeden výraz.
- Kapitoly REST, GraphQL a gRPC piš se stejnými podnadpisy, aby bylo srovnání férové.
- České typografické zvyklosti: `\uv{…}` pro uvozovky, nezlomitelné mezery po jednopísmenných předložkách (`v~`, `s~`, `k~`), `--` pro pomlčku v rozsazích.
- Kód sázej prostředím `kicode`, obrázky a tabulky s popiskem a odkazem v textu.

## Citace a zdroje
- BibLaTeX, norma ISO 690 (nastaveno v šabloně), záznamy do `bibliografie.bib`.
- Každé faktické tvrzení musí mít citaci. **Nikdy nevymýšlej** zdroje, autory, DOI ani čísla stránek; když zdroj nemáš ověřený, napiš to a navrhni, kde ho hledat.
- Upřednostňuj primární zdroje: RFC, oficiální specifikace (GraphQL spec, gRPC/Protobuf dokumentace), Fieldingova disertace, OWASP API Security Top 10, recenzované články.

## Postup práce na kapitole
Text píšu já, Claude mi pomáhá se zdroji a s review. Pro každou kapitolu postupujeme takto:
1. **Návrh studia:** Claude navrhne konkrétní zdroje k aktuální kapitole, včetně stránek a kapitol, které si mám prostudovat. Zdroje hledáme jen k aktuální kapitole, ne dopředu.
2. **Psaní:** text kapitoly sepíšu a dám dohromady sám.
3. **Review:** Claude udělá review mého textu (odbornost, srozumitelnost, styl, logika, chybějící citace) a navrhne úpravy. Text sám nepřepisuje.
4. **Citace a zdroje:** doplníme citace do textu a záznamy do `bibliografie.bib` a použité zdroje uložíme do `Zdroje/<název kapitoly>/`.

Šablonu (ukázkový text, ukázková bibliografie) zatím nečistíme.

## Jak se mnou pracovat
- Odpovídej stručně a přehledně: nejdřív výsledek, pak jen to nejnutnější. Žádné dlouhé seznamy možností ani zbytečné detaily, ať mě to kognitivně nezahlcuje. Víc rozveď, až když se zeptám.
- Nepřepisuj můj existující text bez vyzvání; navrhuj změny a vysvětli proč.
- Změny dělej ve větvi a posílej jako pull request, ne přímo do `main`.
