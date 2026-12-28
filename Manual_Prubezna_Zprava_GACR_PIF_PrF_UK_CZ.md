# Praktický manuál: Podání průběžné (dílčí) zprávy GAČR na PřF UK (zejména pro PIF Outgoing)

*Praktický průvodce krok za krokem zpracovaný na základě podání 1. dílčí zprávy projektu GAČR POSTDOC INDIVIDUAL FELLOWSHIP – OUTGOING v lednu 2026.*

---

## Proč tento manuál vznikl? {#sec-intro}

Tento manuál vznikl jako praktický doplněk k oficiálním fakultním pokynům (*Interní pokyny pro podávání dílčích a závěrečných zpráv GAČR*, které každoročně připravuje Bc. Romana Hogenová z Oddělení projektového řízení). Oficiální pokyny přehledně shrnují obecné požadavky GAČRu pro všechny typy projektů na fakultě. Pokud však zprávu v systému **GRIS** vyplňujete poprvé — a zejména pokud řešíte specifický typ grantu, jako je **PIF Outgoing** nebo projekt s odloženým začátkem řešení — setkáte se v praxi s řadou účetních zkratek (**FÚUP, EO, RZP, UCTV**) a technických specifik v tabulkách GRISu, u kterých není na první pohled zřejmé, jak na sebe jednotlivé systémy (účetnictví UK a GRIS) navazují.

Cílem tohoto dokumentu je proto nabídnout řešitelům na Přírodovědecké fakultě UK názorný návod krok za krokem s ukázkami reálných výkazů, usnadnit jim orientaci při vyplňování zprávy a zároveň ušetřit čas pracovnicím Oddělení projektového řízení (OPŘ) i Ekonomického oddělení (EO) při kontrole zpráv. Velké poděkování patří **Bc. Romaně Hogenové** a **Mgr. Libuši Vaněčkové** za jejich cenné rady a trpělivou metodickou podporu, díky nimž tento přehled mohl vzniknout.

---

## Přehledové schéma: Odkud získat podklady a postup podání zprávy {#sec-schema}

Níže uvedené schéma shrnuje, **jaké dokumenty budete potřebovat, od koho je na fakultě získáte, kam se nahrávají** a **jak na sebe jednotlivé kroky v prosinci a lednu navazují** (kliknutím na libovolný dokument, kontakt nebo krok v interaktivním schématu či v rozcestníku níže přejdete přímo na jeho podrobný popis v manuálu):

![Přehledové schéma podkladů a postupu podání dílčí zprávy GAČR](assets_manual/crop_00_workflow_schema_CZ.png)

### Rychlý rozcestník podle dokumentů a kroků (kliknutím přejdete na detail)

| Dokument / Krok | Od koho jej získáte (Kontakt) | Kam patří a co s ním udělat | Odkaz na detailní popis a vzor |
| :--- | :--- | :--- | :--- |
| **[Přehled čerpání rozpočtu z EO](#doc-rzp)**<br>*(sestava iFIS `PRF_01_RZP`)* | **Ekonomické oddělení (EO)**<br>([Monika Kubečková →](#contact-eo)) | 1. **Nahrát do GRISu** (*Attachments* $\rightarrow$ `Bank account report`)<br>2. Hlavní podklad pro celkové čerpání a FÚUP | [Kap. 3.1: Detail dokumentu →](#doc-rzp)<br>[Úskalí č. 2: Převod do GRISu →](#pitfall-2)<br>[Úskalí č. 3: Zaokrouhlování →](#pitfall-3) |
| **[Položkový výpis z analytického účtu z EO – Náběhy na akce](#doc-uctv)**<br>*(sestava iFIS `PRF_01_UCTV`)* | **Ekonomické oddělení (EO)**<br>([Monika Kubečková →](#contact-eo)) | 1. **Nahrát do GRISu** (*Attachments* $\rightarrow$ `Bank account report`)<br>2. Podklad pro rozdělení cestovného a pobytových nákladů | [Kap. 3.2: Detail dokumentu →](#doc-uctv)<br>[Slovníček: Sestavy z EO →](#gloss-eo)<br>[Úskalí č. 2: Jak číst sestavy z EO →](#pitfall-2) |
| **[Mzdová rekapitulace](#doc-mzdove)** + **[Orientační přehledy čerpání z CIS/Verso](#doc-cis)** | **Mzdové oddělení** ([Markéta Hejná →](#contact-mzdove)) & **Sekretariát** ([Kontakt →](#contact-sekretariat)) | 1. Mzdovou rekapitulaci **poslat e-mailem na OPŘ společně s Draft PDF** ([Bc. R. Hogenové →](#contact-opr))<br>2. Přehledy z CIS/Verso **nenahrávat do GRISu!** | [Kap. 3.3: Mzdová rekapitulace →](#doc-mzdove)<br>[Kap. 3.4: Přehledy CIS/Verso →](#doc-cis)<br>[Slovníček: CIS / MIS / SLR →](#gloss-cis) |
| **[Plán správy dat (Data Management Plan – DMP)](#doc-dmp)** | Vyexportovat z **FAIR Wizardu**<br>([Podpora: Bc. J. Grulich / Mgr. L. Vaněčková →](#contact-dmp)) | 1. **Nahrát do GRISu** (*Attachments* $\rightarrow$ `Data Management Plan`)<br>2. Vyplnit 1 odkazující větu v GRISu na str. 6 | [Kap. 3.5: Detail k DMP →](#doc-dmp)<br>[Slovníček: DMP →](#gloss-dmp)<br>[Úskalí č. 5: Vzor věty k DMP →](#pitfall-5) |
| **[Schválení změny termínu zahájení řešení projektu](#doc-odklad)** *(dopis od GAČRu)* | Váš archiv (dopis od GAČRu před zahájením projektu) | 1. **Nahrát do GRISu** (*Attachments* $\rightarrow$ `Others`)<br>2. Zmínit v komentáři k FÚUPu a osobním nákladům | [Kap. 3.6: Detail dokumentu →](#doc-odklad)<br>[Úskalí č. 4: Odklad zahájení →](#pitfall-4)<br>[Úskalí č. 5: Vzorové texty →](#pitfall-5) |
| **Převod nevyčerpaných prostředků ([FÚUP](#gloss-fuup))** v tabulkách GRISu | Vyplňuje řešitel v GRISu na str. 2, 3 a 6 | Zapsat do sloupce **`To Transf.`** (aby `Refund = 0 K`). **Nepřičítat** do sloupce `Next Year -> Specified`! | [Slovníček: FÚUP / To Transf. →](#gloss-fuup)<br>[Úskalí č. 1: Práce s FÚUPem →](#pitfall-1) |
| **[Náhledové (Draft) a Finální (Final) PDF dílčí zprávy z GRISu](#doc-dz)** | Vygenerovat v GRISu (*Draft* / **Convert to Final**) | 🚨 **Finální PDF soubor nepřejmenovávat!** Poslat e-mailem [Bc. Romaně Hogenové (OPŘ) →](#contact-opr) k odeslání datovou schránkou. | [Kap. 3.7: Draft a Final PDF →](#doc-dz)<br>[Časová osa (Krok 5 a 6) →](#step-5)<br>[Kontrolní checklist (8 bodů) →](#sec-checklist) |

---

## 1. Slovníček pojmů a zkratek {#sec-glossary}

| Zkratka / Pojem | Jak se to jmenuje v GRISu / v praxi | Co to v praxi znamená |
| :--- | :--- | :--- |
| <span id="gloss-dz"></span>**DZ / ZZ** | *Interim and Progress Report* / *Final Report* | **Dílčí zpráva** (průběžná roční zpráva odevzdávaná v lednu) / **Závěrečná zpráva** ([viz kap. 3.7](#doc-dz)). |
| <span id="gloss-fuup"></span>**FÚUP / NÚUP** | **Unused Grant Funds (incl. earmarked fund and reserves)** | **Fond účelově určených prostředků** (resp. *Nespotřebované účelově určené prostředky*). Fond, do kterého na konci kalendářního roku převedete prostředky, které jste v daném roce nevyčerpali, abyste je nemuseli vracet GAČRu a mohli je využít v dalších letech řešení projektu ([viz Úskalí č. 1](#pitfall-1)). |
| <span id="gloss-totransf"></span>**To Transf. (Převést)** | Sloupec **To Transf.** v tabulce *Unused Grant Funds* | Částka z nevyčerpaných prostředků (*Unused*), kterou převádíte do FÚUPu. **Musí se rovnat sloupci *Unused***, jinak zbývající částka spadne do *Refund* (vratky). |
| <span id="gloss-refund"></span>**Refund (Vratka)** | Řádek/sloupec **Refund** | Prostředky, které se vracejí zpět do státního rozpočtu. **Pokud nechcete prostředky vracet GAČRu, musí zde být uvedeno `0 K`.** |
| <span id="gloss-specified"></span>**Specified (Upřesněný plán)** | Sloupec **Specified** (*Next Year*) | Váš rozpočet **nové dotace** na příští rok. **Důležité:** Sem se **nepřičítají** nevyčerpané prostředky z letošního roku (FÚUP)! Součet musí odpovídat schválenému *Plan* pro další rok ([viz Úskalí č. 1](#pitfall-1)). |
| **EO** | Ekonomické oddělení PřF UK (Albertov 6) | Oddělení, které spravuje účetnictví v systému **iFIS** a generuje oficiální účetní sestavy, které jsou vyžadovány jako povinná příloha zprávy pro GAČR ([viz Kontakt](#contact-eo)). |
| <span id="gloss-eo"></span>**Sestavy z EO** (`PRF_01_RZP` a `PRF_01_UCTV`) | Příloha typu **Bank account report** v GRISu | Dva oficiální PDF výkazy vygenerované z účetního systému iFIS (`DB: REAL2`):<br>1. **[Přehled čerpání rozpočtu](#doc-rzp)** (sestava `PRF_01_RZP`, `10324/02432`) – tabulka s plánem, čerpáním a zůstatkem (FÚUP).<br>2. **[Položkový výpis z analytického účtu – Náběhy na akce](#doc-uctv)** (sestava `PRF_01_UCTV`, `10124/02212`) – *výpis ze samostatného analytického účtu* (seznam všech zaúčtovaných položek). ([Jak je číst →](#pitfall-2)) |
| <span id="gloss-cis"></span>**CIS / MIS / SLR / Verso** | [Orientační přehledy čerpání](#doc-cis) (`MIS_SLR`, `SLR`) | Přehledy, které si můžete stáhnout sami nebo prostřednictvím sekretariátu katedry ze systému CIS/Verso (*Aktuální čerpání rozpočtu v Kč*, *Čerpání rozpočtu kumulovaně*). Jsou užitečné pro průběžnou orientaci a kontrolu mezd, ale **nenahrazují oficiální účetní sestavy z EO** (`PRF_01_RZP` a `PRF_01_UCTV`), které vyžaduje GAČR jako povinnou přílohu v GRISu ([viz kap. 3.4](#doc-cis)). |
| <span id="gloss-dmp"></span>**DMP** | Příloha **Data Management Plan** v GRISu | [Plán správy dat](#doc-dmp) (povinná příloha k 1. dílčí zprávě u projektů od soutěže 2025). Tvoří se v aplikaci **FAIR Wizard** (`https://cuni.fair-wizard.com/wizard`) ([viz kap. 3.5](#doc-dmp)). |

---

## 2. Důležité kontakty na PřF UK {#sec-contacts}

1. <span id="contact-opr"></span>**Oddělení projektového řízení (OPŘ) – metodické vedení, kontrola a odeslání zpráv:**

   * **Bc. Romana Hogenová** (`romana.hogenova@natur.cuni.cz`, tel. 221 95 1164)
   * **Uživatelské jméno v GRISu:** `hogenova` *(přidává se jako `Project Editor` pro případ, že řešitel potřebuje pomoci s doplněním financí; samotná kontrola zprávy probíhá zasíláním Draft PDF e-mailem)*.
   * Metodicky vede agendu GAČR na fakultě, kontroluje zaslané návrhy (Draft PDF) dílčích a závěrečných zpráv před podáním a po zfinalizování odesílá finální zprávy datovou schránkou fakulty do GAČRu.

2. <span id="contact-eo"></span>**Ekonomické oddělení (EO) – oficiální účetní sestavy (`PRF_01_RZP` a `PRF_01_UCTV`) a FÚUP:**

   * **Monika Kubečková** (agenda GAČR na EO; v hlavičce výstupů z iFISu může být uvedena i **Lenka Sochůrková Chalupová**, `chalupol@natur.cuni.cz`).
   * **Tip při zadávání e-mailu:** V adresáři fakulty působí více osob s příjmením Chalupová (našeptávač může jako první nabídnout např. *RNDr. Dagmar Chalupovou, Ph.D.* z Katedry fyzické geografie a geoekologie). Paní **Lenka Sochůrková Chalupová** z Ekonomického oddělení nemá akademický titul, podle čehož ji při zadávání v adresáři snadno poznáte. Při komunikaci s EO si vždy zkontrolujte, že píšete **Monice Kubečkové** nebo **Lence Sochůrkové Chalupové** (`chalupol@natur.cuni.cz`).

3. <span id="contact-mzdove"></span>**Mzdové oddělení – mzdové sestavy / rekapitulace mezd:**

   * **Markéta Hejná** (případně vyžádá sekretariát katedry).

4. <span id="contact-sekretariat"></span>**Sekretariát vaší katedry:**

   * Sekretariát katedry vám pomůže s průběžnou kontrolou čerpání během roku. Při přípravě podkladů pro dílčí zprávu v lednu je dobré v žádosti výslovně upřesnit, že kromě běžných přehledů ze systému CIS/Verso (které sekretariáty standardně generují pro rychlou orientaci řešitelů) potřebujete pro GRIS také **oficiální účetní sestavy z EO ([Přehled čerpání `PRF_01_RZP`](#doc-rzp) a [Položkový výpis `PRF_01_UCTV`](#doc-uctv))** a **[Mzdovou rekapitulaci](#doc-mzdove) z mzdového oddělení**, případně si o sestavy z EO napište přímo **Monice Kubečkové**.

5. <span id="contact-dmp"></span>**Oddělení podpory vědy / Data Stewardi PřF UK – podpora k DMP:**

   * **Bc. Jiří Grulich** (`jiri.grulich@natur.cuni.cz`, `openscience@natur.cuni.cz`, tel. 221 95 1259) – fakultní koordinátor DMP / Data Steward pro celou PřF UK.
   * **Mgr. Libuše Vaněčková** (`turjanic@natur.cuni.cz`) – oborová Data Stewardka pro biologickou sekci.
   * Poskytují vynikající metodickou podporu a konzultace při přípravě a exportu **[Plánu správy dat (DMP)](#doc-dmp)** v nástroji FAIR Wizard (`https://cuni.fair-wizard.com/wizard`).

---

## 3. Přehled potřebných dokumentů a příloh (Co je co, od koho to získat a kam to patří) {#sec-documents}

Při přípravě dílčí zprávy se setkáte se **7 druhy dokumentů**. Aby nedošlo k záměně mezi interními přehledy pro fakultní kontrolu a povinnými přílohami pro GAČR, zde je jejich podrobný přehled:

### 3.1 Přehled čerpání rozpočtu z EO *(sestava iFIS `PRF_01_RZP`)* {#doc-rzp}

* **Co to je:** Oficiální souhrnná účetní sestava z fakultního účetního systému **iFIS (`DB: REAL2`, sestava `10324/02432`)**, která zobrazuje schválený rozpočet projektu, skutečné čerpání za daný kalendářní rok a konečný zůstatek ([FÚUP](#gloss-fuup)) rozdělený na věcné a osobní náklady.
* **Od koho ji získáte:** **Ekonomické oddělení (EO)** – [Monika Kubečková](#contact-eo) (buď přímo e-mailem, nebo prostřednictvím [sekretariátu katedry](#contact-sekretariat); EO ji generuje po uzavření účetnictví za uplynulý rok, zpravidla kolem 12.–14. ledna).
* **Jak dokument poznat:** Soubor má v názvu prefix `PRF_01_RZP__10324_...pdf` a v pravém horním rohu hlavičky je uvedeno `DB: REAL2` ([viz ukázka sestavy v Úskalí č. 2](#pitfall-2)).
* **Kam patří a jak s ním naložit:**
  1. **Nahrává se jako povinná příloha do GRISu** (str. 7 *Attachments* $\rightarrow$ typ **`Bank account report`**).
  2. **Slouží jako hlavní podklad pro vyplnění čísel v GRISu** – první řádek `19.1 Rozpočet celkem` určuje celkové čerpání (`Drawn`) a celkový FÚUP (`Unused / To Transf.`) po zaokrouhlení na celé tisíce Kč ([viz Úskalí č. 2](#pitfall-2) a [Úskalí č. 3](#pitfall-3)).

### 3.2 Položkový výpis z analytického účtu z EO – Náběhy na akce *(sestava iFIS `PRF_01_UCTV`)* {#doc-uctv}

* **Co to je:** Oficiální položkový výpis všech zaúčtovaných účetních operací projektu ze systému **iFIS (`DB: REAL2`, sestava `10124/02212`)**. V terminologii GAČRu jde o povinný *výpis ze samostatného analytického účtu*.
* **Od koho ji získáte:** **Ekonomické oddělení (EO)** – [Monika Kubečková](#contact-eo) (zasílá se společně se sestavou `PRF_01_RZP`).
* **Jak dokument poznat:** Soubor má v názvu prefix `PRF_01_UCTV__10124_...pdf` a obsahuje tabulku jednotlivých účetních dokladů, čísel účtů (`5121302`, `5211302`, `5491308` atd.) a jednotlivých částek ([viz ukázka sestavy v Úskalí č. 2](#pitfall-2)).
* **Kam patří a jak s ním naložit:**
  1. **Nahrává se jako druhá povinná účetní příloha do GRISu** (str. 7 *Attachments* $\rightarrow$ typ **`Bank account report`**).
  2. **Slouží k rozklíčování souhrnných položek do řádků GRISu** – zejména k rozdělení cestovného na konference (*Travel costs*) a cest na místo stáže (*Travel expenses to the place of the internship and back*) a k ověření částky zvýšených životních nákladů (*Increased cost of living*) ([viz Úskalí č. 2](#pitfall-2)).

### 3.3 Mzdová rekapitulace *(přehled vyplacených mezd a odvodů)* {#doc-mzdove}

* **Co to je:** Přehled vyplacených hrubých mezd, zákonných odvodů na sociální a zdravotní pojištění, příspěvku do sociálního fondu (SF) a výše odpracovaných úvazků (FTE) členů řešitelského týmu za uplynulý rok.
* **Od koho ji získáte:** **Mzdové oddělení** ([Markéta Hejná](#contact-mzdove)) nebo prostřednictvím [sekretariátu katedry](#contact-sekretariat) (často označovaná jako sestava `SLR`).
* **Kam patří a jak s ní naložit:**
  1. **Posílá se e-mailem na OPŘ ([Bc. Romaně Hogenové](#contact-opr)) společně s [Náhledovým PDF (Draft)](#doc-dz)** ke kontrole osobních nákladů a skutečně odpracovaných úvazků (FTE) – s finálním PDF se pak již znovu neposílá.
  2. **Do GRISu se jako příloha nenahrává.**

### 3.4 Orientační přehledy čerpání ze systému CIS/Verso *(sestavy `MIS_SLR`)* {#doc-cis}

* **Co to je:** Interní přehledové sestavy (*Aktuální čerpání rozpočtu v Kč*, *Čerpání rozpočtu kumulovaně*), které si může řešitel nebo [sekretariát katedry](#contact-sekretariat) kdykoliv vygenerovat z fakultního informačního systému CIS/Verso.
* **Kam patří a na co si dát pozor:**
  1. Slouží **výhradně pro vaši průběžnou orientaci** a pro předběžné vyplnění nástřelu zprávy (*Draft*) před 10. lednem, dokud Ekonomické oddělení neuzavře účetnictví.
  2. ⚠️ **Nikdy tyto přehledy nenahrávejte do GRISu místo oficiálních sestav z EO ([`PRF_01_RZP`](#doc-rzp) a [`PRF_01_UCTV`](#doc-uctv))!** Nemají formát účetní sestavy ze systému iFIS (`DB: REAL2`), který vyžaduje GAČR.

### 3.5 Plán správy dat *(Data Management Plan – DMP)* {#doc-dmp}

* **Co to je:** Dokument popisující správu, ukládání a zpřístupňování výzkumných dat v projektu podle principů FAIR. Je povinnou přílohou k 1. dílčí zprávě u všech projektů počínaje soutěží 2025 (v dalších letech řešení se přikládá v případě jeho aktualizace).
* **Odkud jej získáte:** Vyplníte jej sami v univerzitní webové aplikaci **FAIR Wizard** (`https://cuni.fair-wizard.com/wizard`) a vyexportujete do formátu **PDF**. Vynikající metodickou podporu a kontrolu před exportem poskytuje fakultní koordinátor DMP [Bc. Jiří Grulich](#contact-dmp) (a pro biologickou sekci Data Stewardka [Mgr. Libuše Vaněčková](#contact-dmp)).
* **Kam patří a jak s ním naložit:**
  1. **Nahrává se jako povinná příloha do GRISu** (str. 7 *Attachments* $\rightarrow$ typ **`Data Management Plan`**).
  2. Současně na str. 6 v GRISu (sekce *Supplement data $\rightarrow$ Data Management Plan*) vyplníte krátkou odkazující větu: *„Summary DMP for project is attached to report.“* ([viz Úskalí č. 5](#pitfall-5)).

### 3.6 Schválení změny termínu zahájení řešení projektu *(dopis od GAČRu)* {#doc-odklad}

* **Co to je:** Oficiální vyrozumění (PDF dopis) od GAČRu, kterým vám byl před zahájením grantu schválen odklad začátku řešení projektu nebo výjezdu na zahraniční stáž (např. posun z 1. 7. na 1. 9.). **Týká se pouze projektů, které o odklad zahájení žádaly.**
* **Odkud jej získáte:** Z vašeho archivu dokumentů k projektu (případně od OPŘ, přes které žádost před zahájením projektu odcházela).
* **Kam patří a jak s ním naložit:**
  1. **Nahrává se do GRISu** (str. 7 *Attachments* $\rightarrow$ typ **`Others`**).
  2. V textovém zdůvodnění osobních nákladů a FÚUPu na něj odkážete jako na důvod nižšího čerpání v 1. roce řešení ([viz Úskalí č. 4](#pitfall-4) a [Úskalí č. 5](#pitfall-5)).

### 3.7 Náhledové (*Draft*) a Finální (*Final*) PDF dílčí zprávy vygenerované z GRISu {#doc-dz}

* **Co to je:** Samotný formulář dílčí zprávy vygenerovaný přímo v aplikaci GRIS:
  * **Náhledové PDF (*Draft*):** Má přes stránky šikmý vodoznak `Draft`. Slouží ke kontrole zprávy na OPŘ – posílá se e-mailem [Bc. Romaně Hogenové](#contact-opr) do fakultního termínu (cca 10. ledna) společně se [Mzdovou rekapitulací](#doc-mzdove), a po případných úpravách čísel se zasílá opravené *Draft PDF* znovu e-mailem až do jejího konečného odsouhlasení.
  * **Finální PDF (*Final*):** Vznikne teprve po odsouhlasení *Draft PDF* a nahrání všech příloh kliknutím na tlačítko **`Convert to Final`** v GRISu. Má vodoznak `Final` a automaticky vygenerovaný číselný název ve tvaru `<ID>_DZ.pdf` (např. `2536926_DZ.pdf`).
* **Kam patří a kritické pravidlo:**
  * Finální PDF pošlete e-mailem [Bc. Romaně Hogenové (OPŘ)](#contact-opr), která je po kontrole odešle datovou schránkou fakulty do GAČRu.
  * 🚨 **KRITICKÉ PRAVIDLO:** Finální PDF soubor `<ID>_DZ.pdf` **v žádném případě nepřejmenovávejte** (nepřidávejte do názvu své příjmení ani číslo grantu)! Pokud změníte název souboru, po odeslání datovou schránkou se v systému GAČR nespáruje s online formulářem.

---

## 4. Časová osa a postup krok za krokem {#sec-timeline}

| Termín | Co je potřeba udělat |
| :--- | :--- |
| <span id="step-1"></span>**Krok 1: Polovina prosince** (cca 12.–15. 12.) | GAČR otevírá aplikaci **GRIS** (`http://www.gris.cz/`) a Bc. Romana Hogenová rozesílá interní fakultní pokyny.<br>1. Přihlaste se do GRISu.<br>2. V záložce **Users** u svého projektu přidejte uživatelku **`hogenova`** v roli **`Project Editor`** ([viz Kontakt OPŘ](#contact-opr) – slouží pro případ, že byste potřebovali pomoci s doplněním financí). |
| <span id="step-2"></span>**Krok 2: Začátek ledna** (cca 2.–8. 1.) | 1. Připravte si **[Plán správy dat (DMP)](#doc-dmp)** ve FAIR Wizardu (v případě dotazů se obraťte na fakultního koordinátora DMP [Bc. Jiřího Grulicha nebo na Mgr. Libuši Vaněčkovou](#contact-dmp) pro biologii) a vyexportujte ho do PDF.<br>2. Požádejte [sekretariát katedry](#contact-sekretariat) nebo přímo [EO (Monika Kubečková)](#contact-eo) a [mzdové oddělení (Markéta Hejná)](#contact-mzdove) o **[Přehled čerpání rozpočtu (`PRF_01_RZP`)](#doc-rzp), [Položkový výpis z účtu (`PRF_01_UCTV`)](#doc-uctv) a [Mzdovou rekapitulaci](#doc-mzdove)** k vašemu projektu (uveďte registrační číslo projektu a číslo akce na fakultě). *Pozn.: EO uzavírá účetnictví a zpřístupňuje finální FÚUP postupně, zpravidla kolem 12.–14. ledna.* |
| <span id="step-3"></span>**Krok 3: Fakultní termín** (cca **10. ledna**) | 1. Vyplňte v GRISu finanční tabulky (zatím alespoň podle [orientačních přehledů z CIS/Verso](#doc-cis)) a textová zdůvodnění ([viz Vzorové texty](#pitfall-5)). Nezapomeňte správně zapsat FÚUP do `To Transf.` ([viz Úskalí č. 1](#pitfall-1)).<br>2. Vygenerujte v GRISu **[Náhledové PDF (Draft)](#doc-dz)** – má přes stránku vodoznak *Draft*.<br>3. Pošlete **Draft PDF společně se [Mzdovou rekapitulací](#doc-mzdove)** (a přehledem čerpání rozpočtu) e-mailem na `romana.hogenova@natur.cuni.cz` a do e-mailu uveďte informaci o výši a složení FÚUPu (kolik převádíte ve věcných a kolik v osobních nákladech). |
| <span id="step-4"></span>**Krok 4: Doladění a odsouhlasení Draftu** (cca **12.–14. ledna**) | 1. Jakmile EO uzavře účetnictví a obdržíte finální **[Přehled čerpání (`PRF_01_RZP`)](#doc-rzp)** a **[Položkový výpis z účtu (`PRF_01_UCTV`)](#doc-uctv)**, upravte čísla a zaokrouhlení dílčích položek v GRISu tak, aby celkové čerpání i celkový FÚUP na celé tisíce přesně odpovídaly sestavě z EO ([viz Úskalí č. 3](#pitfall-3)).<br>2. Nahrajte do GRISu (sekce **Attachments**) všechny povinné přílohy ([viz kap. 3](#sec-documents) a [Checklist](#sec-checklist)).<br>3. **Důležité:** Bc. Romana Hogenová zprávy nekontroluje přímo v GRISu (do GRISu vstupuje jen tehdy, když má řešitel problém doplnit finance). Vygenerujte proto **opravené Náhledové PDF (Draft)** a pošlete jí ho znovu e-mailem ke kontrole – případné úpravy ladíte zasíláním *Draft PDF* e-mailem **až do jejího konečného odsouhlasení**. |
| <span id="step-5"></span>**Krok 5: Finalizace a odeslání na OPŘ** (nejpozději **14. ledna**) | 1. Teprve **po konečném odsouhlasení Draft PDF** ze strany Bc. Romany Hogenové zprávu v GRISu **zfinalizujte (Convert to Final)** a stáhněte **[Finální PDF zprávy](#doc-dz)** (má vodoznak *Final* a číselný název `<ID>_DZ.pdf`).<br>2. **KRITICKÉ PRAVIDLO: Finální PDF soubor (`<ID>_DZ.pdf`) V ŽÁDNÉM PŘÍPADĚ NEPŘEJMENOVÁVEJTE!** Pokud změníte název souboru, po odeslání datovou schránkou se v systému GAČR nespáruje s online formulářem!<br>3. Pošlete samotný nepřejmenovaný finální PDF soubor e-mailem Bc. Romaně Hogenové *(mzdovou rekapitulaci již znovu neposíláte – zasílala se s Draft PDF ke kontrole)*. |
| <span id="step-6"></span>**Krok 6: Po 15. lednu** (termín GAČR je 15. 1.) | OPŘ odešle zprávu datovou schránkou do GAČRu. V GRISu si v tabulce **Project Versions** můžete ověřit, že ve sloupci **`ISDS Reception Confirmed`** svítí **`Yes`**. |

---

## 5. Nejčastější úskalí v GRISu (a jak postupovat správně) {#sec-pitfalls}

### Úskalí č. 1: Práce s FÚUPem – proč se nevyčerpané prostředky nepřičítají do sloupce *Specified* na další rok {#pitfall-1}

Při prvním vyplňování zprávy svádí logika k této úvaze: *„Letos jsem na cestovném nevyčerpal 33 000 Kč a chci je využít příští rok. V letošním čerpání (Drawn) tedy uvedu o 33 K méně a v plánu na příští rok (Next Year -> Specified) přičtu 33 K.“*

**CO SE STANE, POKUD FÚUP PŘIČTETE DO *SPECIFIED* (CHYBNÝ POSTUP):**

1. Váš celkový rozpočet na další rok (*Next Year -> Specified*) vzroste z původně schválených `1,559 K` na `1,592 K` (čímž by došlo k překročení schválené roční dotace o 33 tis. Kč).

2. GRIS okamžitě zobrazí varování:

   > *„Your requested changes in funding require an Amendment to the Contract/Authorization.“* (Požadované změny vyžadují dodatek ke smlouvě!)
3. Navíc pokud v tabulce *Unused Grant Funds* nevyplníte sloupec **To Transf.**, systém všechny nevyčerpané prostředky z letošního roku (`253 K`) automaticky zařadí do řádku **Refund** (tedy jako vratku do státního rozpočtu).

**SPRÁVNÝ POSTUP:**

* Sloupec **`Next Year -> Specified`** v tabulkách představuje **pouze novou dotaci, kterou vám GAČR poskytne v příštím roce**. Jeho součet **musí zůstat shodný se schváleným `Next Year -> Plan`** (v našem příkladu `1,559 K`, tj. `1,154 K` věcné a `405 K` osobní náklady).
* **FÚUP (*Unused Grant Funds*) se v číselných tabulkách eviduje zcela samostatně mimo rozpočet nové dotace na další rok.**
* Vše, co jste v daném roce nevyčerpali (`Subsidy - Drawn = Unused`, v našem příkladu `779 K - 525 K = 254 K`), se automaticky zobrazí v tabulce **`Unused Grant Funds (incl. earmarked fund and reserves)`** ve sloupci **`Unused`** (`196 K` Material costs, `58 K` Personnel costs, Total `254 K`).
* Vaším úkolem je **vepsat stejné částky do vedlejšího sloupce `To Transf.`** (`196 K` Material costs, `58 K` Personnel costs) a současně do tabulky **`Distribution of costs according to participants`** do sloupce **`Next Year -> To Transf.`** (`254 K`).
* Tím řádek **`Refund` klesne na `0 K`** a celkový sloupec `Specified` na další rok zůstane na schválených `1,559 K`.
* **Kde se uvede, jak prostředky z FÚUPu využijete v příštím roce?** Pouze **slovní specifikací v textovém poli** (*Specification and justification of drawing individual cost items in the following year* a v poli *Unused funds - justification of formation and drawing plan for the following year* – [viz Úskalí č. 5](#pitfall-5)). V číselných tabulkách rozpočtu na příští rok se FÚUP k položkám nepřičítá.

#### Srovnání tabulky v GRISu: Chybně (První nástřel) vs. Správně (Finální verze)

| Část tabulky v GRISu | Chybně (Draft 1) | Správně (Finální verze) | Vysvětlení |
| :--- | :---: | :---: | :--- |
| **Billing and plan: Previous Year -> Subsidy / Drawn** | `779 K` / `526 K` | `779 K` / `525 K` | Čerpání `525 226,01 Kč` se zaokrouhluje na `525 K`. |
| **Billing and plan: Next Year -> Plan / Specified** | `1,559 K` / **`1,592 K`** ❌ | `1,559 K` / **`1,559 K`** ✅ | `Specified` nesmí překročit `Plan`. FÚUP se sem nepřičítá. |
| **Unused Grant Funds: Material -> Unused / To Transf.** | `195 K` / **`0 K`** ❌ | `196 K` / **`196 K`** ✅ | Je nutné vyplnit `To Transf.`, aby se prostředky převedly do FÚUP. |
| **Unused Grant Funds: Personnel -> Unused / To Transf.** | `58 K` / **`0 K`** ❌ | `58 K` / **`58 K`** ✅ | Stejně tak u osobních nákladů. |
| **Unused Grant Funds: Refund** | **`253 K`** ❌ *(Vratka!)* | **`0 K`** ✅ | Nula v `Refund` znamená, že se žádné prostředky nevracejí. |
| **Participants: Investigator -> Refund / Specified / To Transf.** | `253 K` / `1,592 K` / `0 K` ❌ | `0 K` / `1,559 K` / `254 K` ✅ | I v dolní tabulce řešitele musí být `254 K` ve sloupci `To Transf.`. |

![GRIS str. 2 – CHYBNĚ (První nástřel před kontrolou na fakultě)](assets_manual/crop_03a_gris_fuup_wrong_CZ.png)

![GRIS str. 2 – SPRÁVNĚ (Finální schválená zpráva)](assets_manual/crop_03b_gris_fuup_correct_CZ.png)

---

### Úskalí č. 2: Jak číst sestavy z EO ([Přehled čerpání `PRF_01_RZP`](#doc-rzp) a [Položkový výpis `PRF_01_UCTV`](#doc-uctv)) a převést je do GRISu u PIF Outgoing {#pitfall-2}

Když obdržíte z Ekonomického oddělení oficiální sestavy ([Přehled čerpání rozpočtu `PRF_01_RZP`](#doc-rzp) a [Položkový výpis z analytického účtu `PRF_01_UCTV`](#doc-uctv)), je potřeba počítat s tím, že **účetní kategorie Univerzity Karlovy mají jiné názvy než řádky v GRISu pro PIF Outgoing**.

Zejména věnujte pozornost těmto dvěma položkám:

1. **Zvýšené životní náklady v zahraničí (*Increased cost of living*, u PIF Outgoing např. 81 000 Kč/měsíc):**

   * Univerzita Karlova nemá samostatný účet s názvem „Zvýšené životní náklady“. V sestavě `PRF_01_RZP` je proto najdete uvedené na řádku **`19.1.2.3 Náklady na ost. služby a nemat. nákl.`** (v našem příkladu `324 000,00 Kč` za 4 měsíce). V detailní sestavě `PRF_01_UCTV` jsou pak zaúčtované pod účtem **`5491308 - HČ-ostatní náklady`** (*„práce mimo ČR“*, 3× 81 000 Kč) a případně **`5181308 - HČ-ostraha a bezpeč. služby`** (*„Předpis - zvýšené náklady“*, 1× 81 000 Kč).
   * **Důležité:** V GRISu (str. 4, *Breakdown of subsidy items -> Material costs*) se tato částka **nezapisuje** do řádku *Other services costs and non-material costs*, ale do samostatného řádku **`Increased cost of living`** (`324 K`), zatímco v *Other services costs and non-material costs* zůstává `0 K`.
2. **Cestovní náklady (*Travel costs* vs. *Travel expenses to the place of the internship and back*):**

   * V účetnictví UK (`PRF_01_RZP` řádek `19.1.2.2 Cestovní náklady` / účet `5121302 - HČ-cestovné zahraničí`) jsou **všechny zahraniční cesty sečteny v jedné položce** (např. `55 656,01 Kč`).
   * V GRISu se však zvlášť uvádí běžné cestovné na konference (**`Travel costs`**) a zvlášť cestovné na místo stáže a zpět (**`Travel expenses to the place of the internship and back`**). Částku proto rozdělte podle jednotlivých cestovních příkazů uvedených v sestavě `PRF_01_UCTV`.

#### Převodní tabulka: Sestava EO (`PRF_01_RZP` / `UCTV`) $\rightarrow$ Tabulka v GRISu (str. 4)

| Řádek v `PRF_01_RZP` (Účet v `UCTV`) | Částka v RZP (2025) | Kam položka patří v GRISu (*Breakdown of subsidy items*) | Částka v GRISu (`Drawn`) |
| :--- | :---: | :--- | :---: |
| **19.1.1 Výnosy** (`6915200 - GAČR`) | `-779 000,00 Kč` | **Total Provider project subsidy -> Financing** | `779 K` |
| **19.1.2.1 Materiální náklady** | `0,00 Kč` | **Material costs** | `0 K` |
| **19.1.2.2 Cestovní náklady** (`5121302`) | `55 656,01 Kč` | Rozdělit na:<br>1. **Travel costs** (konference)<br>2. **Travel expenses to the place of the internship and back** | `22 K`<br>`24 K` |
| **19.1.2.3 Náklady na ost. služby a nemat. nákl.** (`5491308` + `5181308`) | `324 000,00 Kč` | **Increased cost of living** *(nikoliv Other services!)*<br>**Other services costs and non-material costs** | `324 K`<br>`0 K` |
| **19.1.2.4 Doplňkové (režijní) náklady** (`5491311`) | `10 000,00 Kč` | **Additional (overhead) costs** | `10 K` |
| *Součet Věcných nákladů (19.1.2)* | *`389 656,01 Kč`* | **Material costs -> Total** *(upraveno dle zaokrouhlení FÚUP)* | **`380 K`** *(FÚUP `196 K`)* |
| **19.1.3.1 Mzdy ...** (`5211302`) | `100 558,00 Kč` | **Personnel costs (summary)** + tabulka **Salary/FTE** | `100 K` |
| **19.1.3.4 Sociální a zdravotní poj. a SF** (`5241301` + `5241303` + `5491363`) | `35 012,00 Kč` *(33 988 + 1 024)* | **Social and health insurance and SF** | `45 K` *(spolu s věcnými srovnáno na celkový FÚUP)* |
| *Součet Osobních nákladů (19.1.3)* | *`135 570,00 Kč`* | **Personnel costs -> Total** | **`145 K`** *(FÚUP `58 K`)* |
| **19.1 Rozpočet celkem (Čerpání / Zůstatek)** | **Čerpáno: `525 226,01 Kč`**<br>**Zůstatek: `253 773,99 Kč`** | **Total Drawn: `525 K`**<br>**Total Unused / To Transf. (FÚUP): `254 K`** | **`525 K` / `254 K`** |

#### Ukázky z výkazů a tabulky v GRISu (anonymizované výřezy s vyznačením klíčových míst)

![Účetní sestava #1 z EO: Přehled čerpání rozpočtu (PRF_01_RZP)](assets_manual/crop_01_ifis_rzp_CZ.png)

![Účetní sestava #2 z EO: Položkový výpis z analytického účtu – Náběhy na akce (PRF_01_UCTV)](assets_manual/crop_02_ifis_uctv_CZ.png)

![Strana 4 v GRISu: Breakdown of subsidy items (Věcné a osobní náklady + úvazek FTE)](assets_manual/crop_04_gris_subsidy_items_CZ.png)

---

### Úskalí č. 3: Zaokrouhlování na tisíce Kč a soulad se sestavou z EO {#pitfall-3}

V GRISu se všechny finanční údaje vyplňují v **celých tisících Kč (`K`)**. Pokud byste zaokrouhlili každou dílčí položku samostatně podle matematických pravidel (např. mzda `100 558 Kč` $\rightarrow$ `101 K`, cestovné `24 344 Kč` $\rightarrow$ `25 K`), součet zaokrouhlených položek v GRISu by v našem příkladu vyšel `527 K` a systém by vypočítal FÚUP (`Unused`) pouze `252 K`.

Při kontrole se však vychází z **celkového zůstatku projektu (`19.1 Rozpočet celkem -> Zůstatek`)** na oficiální sestavě [Přehled čerpání rozpočtu z EO (`PRF_01_RZP`)](#doc-rzp) (`253 773,99 Kč`), což po zaokrouhlení na celé tisíce odpovídá částce **`254 K`** (a celkové čerpání `525 226,01 Kč` odpovídá **`525 K`**).

> **Zlaté pravidlo pro zaokrouhlování:**
>
> Vždy vycházejte z prvního souhrnného řádku sestavy `PRF_01_RZP` (`19.1 Rozpočet celkem`):
>
> * **Čerpání celkem** (zaokrouhleno na tisíce Kč) = hodnota, které musí v GRISu odpovídat celkové **`Drawn`** (`525 K`).
> * **Zůstatek** (zaokrouhleno na tisíce Kč) = hodnota, které musí v GRISu odpovídat celkové **`Unused` / `To Transf.`** (`254 K`).
>
> Jednotlivé dílčí položky na straně 4 v GRISu (`Salary`, `Travel costs`, `Travel expenses`) zaokrouhlete o 1 tisíc Kč nahoru či dolů tak, aby jejich součet přesně odpovídal celkovému čerpání (`525 K`) a výsledný FÚUP vyšel přesně `254 K`. Současně zkontrolujte, aby stejná zaokrouhlená čísla byla uvedena i ve slovním komentáři na straně 5 a 6.

---

### Úskalí č. 4: Odklad zahájení projektu/stáže (např. o 2 měsíce) a specifika 1. roku řešení {#pitfall-4}

Pokud jste před zahájením projektu žádali GAČR o posun začátku řešení (např. z `1. 7. 2025` na `1. 9. 2025`), obdrželi jste od GAČRu **[Schválení změny termínu zahájení řešení projektu](#doc-odklad)**. Z toho plynou pro 1. dílčí zprávu čtyři důležité body:

1. **Nezaškrtávejte odchylku od plánu:**
   V GRISu **nezaškrtávejte** políčko *„There is a significant deviation from the original project plan“*. Schválený posun začátku řešení nepředstavuje odchylku od vědeckého plánu projektu.

2. **Nevyplňuje se vědecký rozbor řešení (Část DC / Implementation analysis):**
   U projektů po 1. roce řešení (pokud nenastal významný odklon od řešení projektu) se **nevyplňuje odborná zpráva o postupu prací**. Vyplňují se pouze finanční tabulky, zdůvodnění čerpání, DMP a přílohy.

3. **Jak naložit s prostředky za posunuté 2 měsíce z roku 2025:**
   Přestože projekt začal až 1. 9. 2025 (takže v roce 2025 probíhal 4 měsíce místo původně plánovaných 6), GAČR zaslal v roce 2025 dotaci na celých 6 měsíců (`779 K`). Nevyčerpané prostředky na 2 měsíce mezd a zvýšených životních nákladů (celkem `219 K`) **převedete do FÚUPu (`To Transf.`)**. V roce 2026 je čerpat nebudete (protože na rok 2026 máte schválený plný 12měsíční rozpočet), takže je na konci roku 2026 v další dílčí zprávě opět převedete ve FÚUPu do roku 2027, kdy z nich pokryjete poslední 2 měsíce zahraniční stáže (červenec–srpen 2027).
4. **Přiložte schvalovací dopis od GAČRu do příloh:**
   Do sekce **Attachments** v GRISu nahrajte jako typ **`Others`** PDF dokument **[Schválení změny termínu zahájení řešení projektu](#doc-odklad)**.

---

### Úskalí č. 5: Vzorové texty zdůvodnění do GRISu {#pitfall-5}

V GRISu se na straně 5 a 6 vyplňují anglická textová zdůvodnění čerpání za uplynulý rok, plánu na další rok a tvorby FÚUPu. Níže uvádíme reálné formulace schválené oborovým panelem GAČR bez připomínek, které můžete využít jako vzor:

#### A) *Specification and justification of drawing individual cost items in the previous year* (Str. 5)

* **Material costs:** `Not allocated.`
* **Travel costs:**

  > *Total cost: 22 thousand CZK. The cost of travel was lower than anticipated because the SCAPE conference was organised in Spain, which significantly reduced travel expenses. The unspent resources are requested to be transferred to the following year.*

* **Other services costs and non-material costs:** `Not allocated.`
* **Personnel cost:**

  > *Personnel costs: 145 thousand CZK*  
  > *Salary of the principal investigator: 100 thousand CZK (full-time contract: design of methods, data collection and analysis, interpretation of data and preparation of publications together with a foreign host)*  
  > *Social and health insurance and SF (45 thousand CZK): compulsory payroll deductions*  
  > *The personnel cost was lower than anticipated due to the change in the start of the internship abroad, which the GAČR committee approved.*

  *(Pozn.: Nezapomeňte na str. 4 v tabulce Salary/FTE upravit sloupec Drawn FTE podle skutečného počtu měsíců – např. místo 0.50 FTE uvést 0.33 FTE za 4 měsíce).*
* **Increased cost of living and Travel Expenses:**

  > *Total cost: 348 thousand CZK*  
  > *Increased cost of living for the Principal Investigator, according to the conversion rate for Spain: 324 thousand CZK and travel costs for the Principal Investigator to the fellowship location (Barcelona, Spain): 24 thousand CZK*

* **Justification for the cost transfers between items:**

  > *There were no cost shifts from the project proposal.*

![Strana 5 v GRISu: Zdůvodnění čerpání za uplynulý rok (Previous year)](assets_manual/crop_05_gris_justifications_prev_CZ.png)

#### B) *Specification and justification of drawing individual cost items in the following year* (Str. 6)

* **Travel costs** *(Zde v textovém poli uvedete součet plánu na další rok + převedeného FÚUPu na cesty, přestože v číselné tabulce na str. 4 zůstává ve sloupci Specified původní plán 60 K)*:

  > *Total cost: 88 thousand CZK. Travel costs in the coming year will cover attendance at a minimum of two conferences: ECOFLOR and SCAPE. [...] The travel budget has been increased proportionally using the unspent resources transferred from the previous year.*

* **Personnel cost** *(Pozn.: odvody na další rok se počítají ve výši **34,8 %**)*:

  > *Total cost: 405 thousand CZK, Salary of the principal investigator: 300 thousand CZK (full-time contract: [...]), Social and health insurance and SF (105 thousand CZK): compulsory payroll deductions*

* **Increased cost of living and Travel Expenses:**

  > *Increased cost of living for the Principal Investigator, according to the conversion rate for Spain: 972 thousand CZK. Travel costs for the Principal Investigator to the fellowship location (Barcelona, Spain): 25 thousand CZK.*

* **Unused funds - justification of formation and drawing plan for the following year (Zdůvodnění FÚUPu):**

  > *Total Unused funds: 254 thousand CZK.*  
  > *Part of the funds was not used due to the postponement of the start of the stay abroad (see the attached confirmation from GAČR). These resources will be used at the end of the stay to cover the end of the stay abroad (year 2027), corresponding to the time of the postponement (in total 219 thousand CZK).*  
  > *Part of the funds allocated for travel costs (22 thousand CZK) and travel expenses (6 thousand CZK) was not spent, and it is requested to be carried over to the following year. The lower travel costs are due to the organisation of the SCAPE conference in Spain, which significantly lowered the cost (normally it is organised in Scandinavian countries), and to the postponed start of the stay abroad, resulting in less travel between the place of stay and the Czech Republic. These funds will be spent in the following year.*

* **Data Management Plan – DMP** *(Str. 6 dole – pole Supplement data)*:

  > *Summary DMP for project is attached to report.*

![Strana 6 v GRISu: Plán na další rok (Following year), zdůvodnění FÚUP a DMP](assets_manual/crop_06_gris_justifications_next_CZ.png)

---

## 6. Kontrolní checklist před odesláním finálního PDF na OPŘ {#sec-checklist}

Předtím, než po konečném odsouhlasení *Draft PDF* ze strany Bc. Romany Hogenové kliknete v GRISu na **Convert to Final** a odešlete jí finální PDF, zkontrolujte těchto 8 bodů:

- [ ] **1. Editor v GRISu:** Je uživatelka `hogenova` přidaná v záložce *Users* jako *Project Editor*? ([viz Krok 1](#step-1))
- [ ] **2. Nula ve vratce (*Refund*):** Svítí v tabulkách na str. 2 a 3 v řádku/sloupci **`Refund`** hodnota **`0 K`**? ([viz Úskalí č. 1](#pitfall-1))
- [ ] **3. Vyplněné *To Transf.*:** Rovná se v tabulce *Unused Grant Funds* sloupec **`To Transf.`** sloupci **`Unused`** (u věcných i osobních nákladů) a je stejná částka uvedena i v tabulce *Distribution of costs according to participants* ve sloupci **`To Transf.`**? ([viz Úskalí č. 1](#pitfall-1))
- [ ] **4. Nepřekročený *Specified* na příští rok:** Rovná se celkový **`Next Year -> Specified`** schválenému **`Next Year -> Plan`** (tj. nepřičetli jste FÚUP do číselné tabulky rozpočtu na příští rok) a nezobrazuje se varovná hláška o dodatku ke smlouvě (*Amendment to the Contract*)? ([viz Úskalí č. 1](#pitfall-1))
- [ ] **5. Zaokrouhlení FÚUPu podle EO:** Odpovídá celková částka v `Unused / To Transf.` (v tis. Kč) zaokrouhlenému řádku `19.1 Rozpočet celkem -> Zůstatek` z oficiální sestavy **[Přehled čerpání rozpočtu z EO (`PRF_01_RZP`)](#doc-rzp)**? A shodují se čísla v tabulce na str. 4 s čísly uvedenými v textovém komentáři na str. 5 a 6? ([viz Úskalí č. 3](#pitfall-3))
- [ ] **6. Povinné přílohy nahrané v GRISu (str. 7 – *Attachments*):**
  - [ ] `Bank account report`: **[Přehled čerpání rozpočtu z EO (`PRF_01_RZP`)](#doc-rzp)**
  - [ ] `Bank account report`: **[Položkový výpis z analytického účtu z EO – Náběhy na akce (`PRF_01_UCTV`)](#doc-uctv)**
  - [ ] `Data Management Plan`: **[Plán správy dat (DMP v PDF)](#doc-dmp)** (+ vyplněná odkazující věta v *Supplement data -> Data Management Plan*)
  - [ ] `Others`: **[Schválení změny termínu zahájení řešení projektu (dopis od GAČRu)](#doc-odklad)** *(pokud jste posouvali začátek řešení projektu)*
- [ ] **7. Zfinalizováno v GRISu:** Má vygenerované **[Finální PDF dílčí zprávy](#doc-dz)** přes stránku vodoznak **`Final`** (nikoliv *Draft*)? ([viz Krok 5](#step-5))
- [ ] **8. NEPŘEJMENOVANÝ SOUBOR:** Ponechali jste vygenerovanému **[Finálnímu PDF dílčí zprávy](#doc-dz)** jeho původní číselný název z GRISu (`<ID>_DZ.pdf`)? **Nikdy jej nepřejmenovávejte!** ([viz kap. 3.7](#doc-dz))

![Strana 7 v GRISu: Tabulka povinných příloh (Attachments)](assets_manual/crop_07_gris_attachments_CZ.png)

---

## 7. Na co myslet v dalších letech (2. a 3. dílčí zpráva) {#sec-future}

1. **Evidence FÚUPu po letech:** Při kontrole dalších dílčích zpráv je potřeba mít přehled o historii FÚUPu: *kolik jste v kterém roce a v jaké kategorii (věcné vs. osobní náklady) tvořili FÚUP, kolik jste z něj v dalším roce vyčerpali (`Drawn` v tabulce `Unused Grant Funds`) a kolik převádíte do dalšího období*. Proto doporučujeme archivovat všechny podklady z každého roku řešení v přehledné složkové struktuře (např. `2025_1_Prubezna_zprava/`).

2. **Vědecký rozbor řešení (Část DC) a publikace:** Od 2. dílčí zprávy dále se již vyplňuje také odborná část (**Část DC** – anglicky, doporučený rozsah cca 4 strany A4, písmo min. 11 b.) a přehled publikací s dedikací projektu GAČR a afiliací k PřF UK. U 4letých projektů (jako je PIF Outgoing) se navíc ve zprávě za **3. rok řešení** dokládají výsledky a přikládají kopie publikací obdobně jako u závěrečné zprávy.
