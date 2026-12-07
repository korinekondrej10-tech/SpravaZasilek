Správa zásilek

Zadání

Vytvořte aplikaci pro evidenci zásilek přepravní společnosti.

Společnost přepravuje tři druhy zásilek – standardní, expresní a zahraniční.

U každé zásilky evidujeme:

- číslo zásilky
- adresáta
- hmotnost v kilogramech

Cena za přepravu se vypočítává podle druhu zásilky.

| Druh zásilky | Výpočet ceny | Možnost sledování |

| Standardní | 80 Kč + 10 Kč/kg | Ne |

| Expresní | 150 Kč + 20 Kč/kg | Ano |

| Zahraniční | 250 Kč + 30 Kč/kg | Ano |

Expresní a zahraniční zásilky navíc umožňují sledování průběhu doručování. U těchto zásilek lze zjistit aktuální stav doručení a tento stav změnit.

Zásilka postupně prochází následujícími stavy:

1. Přijata
2. V přepravě
3. Doručena

Po vytvoření sledovatelné zásilky je její počáteční stav „Přijata“. Po doručení již nelze stav zásilky změnit.

Standardní zásilka funkcionalitu sledování nemá.

Požadavky na aplikaci

- Uživatel vybere druh zásilky a zadá potřebné údaje.
- Aplikace vypočítá cenu za přepravu.
- Všechny zásilky budou ukládány do jedné společné kolekce.
- Aplikace zobrazí seznam zásilek včetně jejich cen.
- Uživatel bude moci zobrazit detail vybrané zásilky.
- Uživatel bude moci odebrat vybranou zásilku.
- Aplikace zobrazí celkový počet zásilek a celkovou cenu za jejich přepravu.
- U zásilek podporujících sledování bude možné zobrazit a změnit stav doručení.
- Aplikace umožní zobrazit pouze zásilky podporující sledování.
- Souhrnné údaje se budou počítat ze všech evidovaných zásilek bez ohledu na aktuální filtr.
- Nebude možné vytvořit zásilku bez určení jejího konkrétního druhu.
- Ošetřete nesprávné vstupní hodnoty.

Analýza a návrh

Před samotnou implementací:

1. Navrhněte potřebné třídy.
2. Určete jejich vlastnosti, konstruktory a metody.
3. Identifikujte společné a rozdílné vlastnosti a chování objektů.
4. Rozhodněte, zda využijete abstraktní třídu, rozhraní nebo jejich kombinaci. Své rozhodnutí zdůvodněte.

Implementace

V projektu máte připravené grafické uživatelské rozhraní (GUI). Vaším úkolem je navrhnout a implementovat objektovou strukturu programu a propojit ji s připraveným GUI.

Aplikační logiku umístěte do příslušných tříd. Využijte principy objektově orientovaného programování, polymorfismus a vhodné kolekce.