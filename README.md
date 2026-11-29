# AVANTI STUDIO 0.1.2

Webová aplikace pro GitHub Pages.

- `index.html` – navigace a rychlý editor skladových stavů.
- `pdf.html` – původní sazba a generování PDF přes tiskový dialog, beze změny tiskového rozložení.

První použití: Skladová kolekce → Editor → Import JSON → uprav počty → Export JSON a VYTVOŘIT PDF.

**Pozor:** rozpracovaná data se ukládají jen v daném prohlížeči a zařízení (IndexedDB). Zatím není synchronizace s cloudem ani automatická záloha. Výstup JSON pravidelně stahuj. Veřejný GitHub obsahuje jen kód, nikoli firemní data.

Nejdřív ověřit PDF na stejné sadě dat vůči původnímu editoru před použitím pro zákazníky.

## Novinky 0.1.2
- Nová kolekce: libovolný název včetně více slov (např. ROYAL KASHQAI).
- Nový dekor: výběr kolekce, označení, jedna či více velikostí s počty a volitelná fotografie.
- Obě změny se ukládají do IndexedDB a přenášejí exportem JSON. Původní PDF zůstává stejné.
