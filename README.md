# AVANTI STUDIO 0.1.6 – oprava exportu PDF

## Instalace
Na GitHubu `borkovecP/avanti-studio` nahraď v kořeni soubory `index.html`, `pdf.html`, `README.md` a přidej `version.json` ze ZIPu. Po nasazení obnov stránku (na Macu Cmd+Shift+R).

## PDF
V editoru klepni na **VYTVOŘIT PDF**. Otevře se náhled katalogu; tlačítkem **ULOŽIT JAKO PDF** vyvoláš systémový tisk. V Safari na Macu dole v tiskovém dialogu zvol **PDF → Uložit jako PDF**. V náhledu PDF již nejsou editační funkce.

## Opravy
- Při importu JSON se již automaticky nepřepisuje `base` aktuálním počtem `qty`, takže existující červené označení změn zůstává zachováno.
- Před tiskem se kontroluje existence stránek a načtení obrázků.
- Opraveno zalomení A4; tisk obsahuje jen katalog bez nástrojových tlačítek.
- Export PDF nemění počty, základní počty ani JSON soubor.
- `version.json` je součástí balíčku.

**Důležité:** Pokud byla pole `base` už přepsána ve verzi 0.1.4, tato verze nedokáže zpětně určit, které počty byly červené. Neupravuje stávající skladová data.
