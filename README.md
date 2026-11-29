# AVANTI STUDIO 0.1.7

## Instalace jako webová aplikace
Rozbal ZIP a nahraj **všechny soubory včetně složky `icons`** do kořenové složky GitHub repozitáře `borkovecP/avanti-studio`, kde běží GitHub Pages na HTTPS. Zachovej strukturu souborů. Otevři běžnou webovou adresu aplikace (nikoli soubor `file://`). V Safari na macOS 14+ vyber **Soubor → Přidat do Docku**. Na starším macOS bez této funkce použij běžný zástupce Safari. Samotné přidání do Docku není možné z místního HTML ani na nepodporované verzi macOS.

## Data a barvy
První spuštění webové aplikace v novém úložišti: načti JSON. Průběžné stavy se ukládají lokálně do IndexedDB v dané webové aplikaci. Při dalším novém spuštění se počty ponechají, ale změny se stanou výchozím stavem (černá). Při každém importu JSON se všechny počty také nastaví jako výchozí (černá). V rámci pracovního cyklu změněné počty zčervenají a export PDF přenáší tuto barvu, aniž data mění. JSON pravidelně exportuj jako zálohu; úložiště není cloudová synchronizace a webová aplikace může mít oddělené úložiště od Safari.

## PDF
V editoru klepni na **VYTVOŘIT PDF**, následně **ULOŽIT JAKO PDF**. V systémovém tiskovém dialogu Safari zvol **PDF → Uložit jako PDF**. Otevírá se v rámci stejné webové aplikace. Některé dřívější verze macOS/Safari mohou mít odlišné chování tisku.

## Verze
`version.json` uvádí verzi 0.1.7. `manifest.webmanifest`, `service-worker.js` a `icons/` zajišťují instalovatelnou aplikaci a offline režim. Soubory aktualizuj společně. Aplikace se automaticky nepublikuje: musíš je nahrát do hostingu. 
