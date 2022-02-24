# Konfigurace

Aby jste mohli modul používat je potřeba nastavit:

* Způsoby doručení
* Cenová pravidla

## Způsoby doručení

Po instalaci modulu naleznete v menu: _Stores -> Sales -> Delivery Methods_ dva nové způsoby doručení:

### Packeta 
Tento dopravce nabízí dvě přepravní metody: Pickup Point Delivery a Best Address Delivery.  

**Pickup Point Delivery** - doručení na výdejní místa Zásilkovny a na výdejní místa externích dopravců

**Best Address Delivery** - doručení na adresu prostřednictvím dopravce: 

* CZ - Zásilkovna domů 
* SK - Packeta home
* PL, HU, RO, DE - Doručení na adresu

**Konfigurace dopravce Packeta:**
U dopravce je potřeba nastavit tyto parametry:
* **Enabled for Checkout** - Povolení nebo zakázání přepravce.
* **Title:** Název přepravní metody (bude uvedeno v košíku).  
* **Allowed Methods:** Seznam přepravní metod tohoto dopravce. Ve výchozím nastavení jsou povoleny všechny uvedené metody. Pokud chcete používat jen některé, zrušte volbu _User system value_ a vyberte konkrétní přepravní metody, které chcete používat.
* **API key:** - Váš API klíč který najdete v klientské sekci Zásilkovny [zde](https://client.packeta.com/cs/support/).
* **Max.weight:** - maximální povolená hmotnost objednávky - pokud bude hmotnost u objednávky překročena, přepravce se nebude nabízet v košíku e-shopu.
* **Enable Free Shipping Threshold:** - povolit dopravu zdarma - pokud tuto volbu povolíte bude potřeba zadat částku od které bude doručení zdarma
* **Cash on delivery:** - vyberte platební metody, které představují dobírku
* **Sort Order:** - pořadí přepravní metody v košíku.

### Packeta Carriers 
Dopravce Packeta Carriers rozšiřuje předchozího dopravce Packeta o možnosti doručení na adresu přes externí dopravce. Obsahuje jednu přepravní metodu _Address Delivery_. Tento způsob doručení podporuje externích dopravce Zásilkovny s doručením na adresu. 

**Konfigurace dopravce Packeta Carriers:**

* **Enabled for Checkout** - Povolení nebo zakázání přepravce.
* **Allowed Methods:** - Seznam přepravní metod tohoto dopravce. Ve výchozím nastavení jsou povoleny všechny uvedené metody.
* **Max.weight:** - maximální povolená hmotnost objednávky - pokud bude hmotnost u objednávky překročena, přepravce se nebude nabízet v košíku e-shopu.
* **Enable Free Shipping Threshold:** - povolit dopravu zdarma - pokud tuto volbu povolíte bude potřeba zadat částku od které bude doručení zdarma
* **Sort Order:** - pořadí přepravní metody v košíku.

## Cenová pravidla

Cenová pravidla naleznete v hlavní menu: Packeta -> Pricing rules.
Na této stránce najdete seznam všech zemí, do kterých Zásilkovna doručuje a které tento modul v současné době podporuje (viz. omezení modulu)
1. Pro nastavení cenových pravidel klikněte na tlačítko _Detail_ u příslušné země.
2. V _detailu země_ najdete seznam všech dopravců, které do této země doručují.
3. Vyberte dopravce a povolte volbu _Use carrier_.
4. Nastavte všechny potřebné parametry dopravce:
 * Carrier name - název dopravce, jak se bude zobrazovat v košíku
 * Free shipment threshold - vyplňte částku od které bude dopravné zdarma
 * Zadejte max.hmotnost zásilky a cenu za doručení.  Kliknutím na tlačítko _Add_ můžete zadat více cen pro různé hmotnosti.

Pro uložení nastavení všech dopravců ve vybrané zemi klikněte na tlačítko _Save_ .
Cenová pravidla nastavte pro všechny dopravce, které chcete v e-shopu nabízet. 

# Seznam objednávek
Seznam objednávek s doručením přes Zásilkovnu naleznete v hlavním menu: Packeta -> Orders.
Tato stránka slouží pro export vybraných objednávek do Zásilkovny.
Vybrané objednávky exportujte do CSV souboru, který následně importujete do klientské sekce Zásilkovny [zde](https://client.packeta.com/packets-import/upload).

Export do CSV souboru provedete kliknutím na tlačítko "Export" v pravé horní části. K dispozici jsou 3 typy exportu:
- CSV - only not exported - exportuje všechny dosud neodeslané zásilky
- CSV - selected only - exportuje všechny zásilky které jste vybrali zaškrtnutím checkboxu u příslušené objednávky
- CSV - all records - exportuje všechny záznamy 

# Omezení modulu
* V současné době modul nepodporuje: doručení na adresu mimo EU, dopravce kteří mají zakázanou dobírku, večerní doručení Praha, Brno, Ostrava, Bratislava.
* Modul podporuje pouze *** defaultní košík**, který je součástí výchozí instalace Magento. Modul bohužel nepodporuje OPC třetích stran. 
