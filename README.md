# AVANTI STUDIO 0.1.4 – oprava PDF

## Opraveno

- Tlačítko **VYTVOŘIT PDF** v editoru nejprve uloží aktuální stavy a přejde ve stejné kartě do náhledu PDF. Nevyskakuje další editor ani nové okno, které může Safari blokovat.
- Náhled PDF obsahuje jen stránkový katalog a dvě ovládací tlačítka **ZPĚT DO EDITORU** a **ULOŽIT JAKO PDF**.
- **ULOŽIT JAKO PDF** vyvolá systémový tiskový dialog přímo při kliknutí. Na Macu v tiskovém dialogu zvolit PDF → Uložit jako PDF.
- Dokud se data nenačtou, tisk zůstane zakázaný a zobrazí se příslušná zpráva.
- Data, kolekce, dekory a původní tisková sazba katalogu zůstávají beze změny.

## Instalace

Na GitHubu `borkovecP/avanti-studio` nahradit soubory `index.html`, `pdf.html`, `README.md` těmito soubory v kořenovém adresáři. GitHub Pages zveřejní novou verzi automaticky. V případě staré verze obnovit stránku (Cmd+R).

## Poznámka

Toto je oprava toku tisku, ne nové schválení sazby PDF. Před odesláním zákazníkům porovnat vytvořené PDF s předchozí schválenou verzí. Starý editor měl v tiskové šabloně stále některé texty OSTA.
