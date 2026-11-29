# AVANTI STUDIO 0.1.3

Webová aplikace pro GitHub Pages.

- `index.html` – navigace, editor skladových stavů, tvorba a odebrání kolekcí/dekorů.
- `pdf.html` – stávající sazba a generování PDF přes tiskový dialog, beze změny tiskového rozložení.

## Novinky 0.1.3
- **Odebrat dekor**: tlačítko přímo u názvu dekoru v tabulce. Mazání se potvrdí dialogem a odstraní dekor s rozměry.
- **Odebrat kolekci**: tlačítko aktivní po výběru konkrétní kolekce (ne „Všechny“). Pokud obsahuje dekory, je nutné napsat přesný název kolekce. Odebrání zahrnuje všechny její dekory **ve skladové i neskladové části**. Prázdná kolekce vyžaduje jednoduché potvrzení.
- Změny jsou ukládány do IndexedDB a přenesou se do exportovaného JSON a generovaného PDF.

## Důležité upozornění
**Před mazáním si stáhni export JSON jako zálohu.** Odstranění položek nelze v aplikaci vrátit. Data se ukládají jen v daném prohlížeči a zařízení; není synchronizace s cloudem ani automatická externí záloha.

Původní JSON lze dále importovat. Pozor: import projektu nahrazuje rozpracované stavy. PDF vzhled je potřeba ověřit oproti původnímu editoru před distribucí zákazníkům.

Na GitHub nahraj všechny tři soubory do kořene repozitáře, `index.html` a `README.md` nahradí staré a `pdf.html` zůstane se stejnou funkcí.
