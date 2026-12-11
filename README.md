# Sluch EQ

Systémový ekvalizér pro macOS 14.2 a novější na počítačích s čipy Apple Silicon i Intel. Sluch EQ je nezávislý projekt.

[Web a ukázky](https://ondrejkaci-coder.github.io/SluchEQ/) · [English website](https://ondrejkaci-coder.github.io/SluchEQ/en/) · [Stáhnout pro macOS](https://github.com/ondrejkaci-coder/SluchEQ/releases/latest)

![Hlavní okno Sluch EQ s přepínači audiogramu A/B a Stereo / Mono a měřiči MIC, L a P.](./assets/ekvalizer-1.10.20-cs.png)

Po zapnutí ekvalizéru povol záznam systémového zvuku, pokud se tě macOS zeptá. Barevná křivka znázorňuje odezvu filtrů a čte se proti levé ose v dB. Živé spektrum používá vlastní měřítko a u přehrávaného výstupu zobrazuje levý kanál oranžově a pravý modře, také při zapnuté korekci podle audiogramu. V nabídce Sluch EQ v horní liště najdeš stejný stereofonní graf v menším formátu a název vybraného profilu. V horní liště zobrazuje Sluch EQ logo a stavový indikátor. Vypínač ekvalizéru je v rozbalené nabídce.

![Sluch EQ v nabídce horní lišty se zkráceným názvem profilu a živým stereo spektrem.](./assets/horni-lista-1.10.20-cs.png)

- Volba vstupu a výstupu mění výchozí zvukové zařízení v macOS. Ekvalizér zpracovává přehrávaný výstup. Ikona naslouchadel se aktivuje, když jejich typ aplikace rozpozná z názvu zařízení nebo zvukového zdroje, který poskytne macOS.
- **Importovat TXT…** přijímá parametrické filtry PK, LS a HS nebo GraphicEQ s deseti pevnými pásmy Sluch EQ. Pokud soubor obsahuje obě varianty, Sluch EQ použije parametrické filtry. Po najetí na vlastní profil se v knihovně zobrazí koš. Smazání odebere profil i z uložených nastavení výstupů. V Equalizer APO nech aktivní jen jednu variantu, aby se korekce nesčítala.
- **Naslouchadla** zahrnují 637 položek od 105 značek, včetně Widex MAGNIFY a zařízení z veřejného seznamu Apple MFi. Rok uvedení ani úplné pokrytí Bluetooth Classic veřejný seznam neposkytuje. Podporovaný Mac a verze macOS závisí na způsobu streamování. Na výběr jsou tři společné křivky pro hudbu z Macu. Zdroje jsou uvedeny u jednotlivých položek v katalogu aplikace. [Seznam a požadavky Apple](https://support.apple.com/en-us/106341)
- Jakmile macOS znovu nastaví dříve použité zařízení jako výstup, Sluch EQ obnoví jeho profil, předvolbu, úpravy pásem, předzesílení, vyvážení a stav ekvalizéru. Tlačítko × odebere profil z aktuálního výstupu. U vstupů si aplikace pamatuje změny hlasitosti a ztlumení provedené v Sluch EQ, pokud je zařízení podporuje.
- Přepínač **Korekce** u vybraného profilu umožní porovnat jeho účinek při stejném nastavení pásem a vyvážení. Tlačítko se šipkou u vyvážení vrátí jezdec na střed.
- Měřič **MIC** napravo od L/P ukazuje okamžitou špičku vybraného mikrofonního vstupu. Zapni **Měřit mikrofon** a při prvním použití povol aplikaci přístup. Tyrkysový sloupec měří vstup a při ztlumení zobrazí růžovou ikonu přeškrtnutého mikrofonu. Měření se pozastaví při zavření nebo minimalizaci okna. Zvuk mikrofonu se neukládá ani nepřehrává.
- Měřiče L a P zobrazují nejvyšší dosaženou špičku pro každý kanál. Růžová tečka označuje překročení 0 dBFS. Kliknutím na **Peak Hold** se hodnoty vynulují.
- **Právě hraje** identifikuje aplikaci se zvukovým výstupem. Pro názvy skladeb nebo videí zapni odpovídající volbu v Nastavení. Prohlížeče založené na Chromiu pro čtení názvu potřebují vlastní volbu **Allow JavaScript from Apple Events** a povolení automatizace od macOS. Aplikace vynechává anonymní okna a u karet bez zjištěného přehrávání zobrazuje název prohlížeče.
- V Nastavení lze vybrat češtinu, slovenštinu nebo angličtinu a zapnout spouštění po přihlášení. Část **O autorovi** odkazuje na fotografické portfolio Ondřeje Kačiho.

- **Vytvořit EQ profil…** uloží čistý TXT pro přesnou shodu s modelem v knihovně měření. Tlačítko **Kopírovat zadání** nabídne text s vyplněným modelem pro samostatné dohledání měření.
- **Ztlumit mikrofon** a posuvník hlasitosti vlevo využívají ovládací prvky vstupního zařízení. Při ztlumení svítí ikona vybraného vstupu stejnou růžovou jako popisek Útlum a posuvník je ztmavený a neaktivní. Po odtlumení je ikona zase zelená. Pokud je k dispozici jen vstupní hlasitost, ztlumení ji nastaví na nulu a při odtlumení ji obnoví.
- **Vyrovnat hlasitost** plynule tlumí hlasitější pasáže a opatrně zesiluje tišší zvuk ze systémového výstupu, například z YouTube, VLC a Apple Music. Zapíná zpracování systémového zvuku, používá výstupní omezovač a ukládá se pro každý výstup zvlášť. Ve výchozím stavu je funkce vypnutá.
- **Peak Hold** drží nejvyšší přehrávanou špičku před ořezem. Červené **CLIP** označuje dosažení plné úrovně. Tlačítkem se hodnota vynuluje. Vyvážení obou kanálů se ukládá mezi spuštěními.
- Zkratky v nabídce **Zvuk** tvoří ⌘E pro ekvalizér, ⌘L pro knihovnu, ⌘G pro vytvoření profilu, ⇧⌘M pro mikrofon a ⇧⌘P pro vynulování Peak Hold.

## Reproduktory a externí zvukové karty

- Knihovna má vlastní kategorii **Reproduktory**. Pro integrované reproduktory Macu obsahuje orientační předvolby. Knihovna obsahuje 1 032 profilů externích modelů založených na měřeních. Zdroje a podmínky jsou v [přehledu dat třetích stran](./THIRD_PARTY_NOTICES.md).
- U externího výstupu se vedle **Podpořit vývoj** zobrazí tlačítko **Zvuková karta…**. Ukáže výrobce, vzorkovací frekvenci a počet kanálů, pokud je ovladač poskytne. Hlasitost a ztlumení jsou dostupné, pokud je karta zpřístupňuje přes Core Audio.
- **Vyrovnat hlasitost** reaguje rychleji a dokáže více zesílit tišší pasáže i více utlumit hlasité. Nastavení se pamatuje pro každý výstup a omezovač chrání výstup před digitálním přebuzením. Různé nahrávky se přibližují společné cílové hlasitosti.

V **Nastavení → Upozornění na zvuk** vyber spuštěnou aplikaci. Když po pauze obnoví přehrávání, ikona Sluch EQ v horní liště se na pět sekund zvýrazní.

![Nastavení Sluch EQ s předvolbami a částí O autorovi.](./assets/nastaveni-1.10.20-cs.png)

![Panel externí zvukové karty s parametry zařízení a ovládáním výstupu.](./assets/zvukovka-1.10.20-cs.png)

## Audiogram, mono a zvýraznění řeči

![Kompaktní okno audiogramu s mřížkou prahů pro levé a pravé ucho.](./assets/audiogram-1.10.20-cs.png)

- Přepínač **Stereo / Mono** vedle **Vyvážení** sloučí oba kanály před korekcí. Na stereofonním výstupu aplikuje na společný signál vlastní korekci pro každé ucho. Volba Mono se ukládá pro daný výstup.
- **A/B** vedle **Audiogram…** se zpřístupní po zapnutí platného audiogramu na stereofonním výstupu. **A** přehrává bez audiogramu a přibližuje hlasitost variantě **B**, která používá nastavenou korekci. Ostatní úpravy zvuku zůstávají při porovnání aktivní.

- Otevři **Audiogram…** a zadej prahy v dB HL pro levé a pravé ucho. Použít můžeš také CSV se sloupci Hz, levé ucho a pravé ucho. Využívané frekvence jsou 250, 500, 1000, 2000, 3000, 4000, 6000 a 8000 Hz. Mezi zadanými body aplikace hodnoty dopočítá. Každé ucho potřebuje pro vznik korekce alespoň dva body.
- **Použít nezávislou korekci L/P** zapne dvě oddělené křivky ve stereo výstupu. Korekce je orientační pro přehrávání z Macu, omezuje zesílení v jednotlivých pásmech a používá společnou rezervu hlasitosti. Zadané hodnoty a volba korekce se ukládají místně pro daný výstup.
- **Zvýraznit řeč** dynamicky upravuje pásmo řeči ve středu stereofonního zvuku a mírně tlumí zvuk po stranách. Účinek závisí na tom, jak je dialog a doprovod namíchaný.
- Tři výchozí křivky z katalogu naslouchadel slouží jako výchozí bod. U každého konkrétního profilu si aplikace na daném výstupu pamatuje vlastní úpravy pásem, předvolbu a předzesílení. Audiogram přidává osobní korekci podle uší.

Příklad formátu CSV (hodnoty jsou pouze ukázka):

```csv
Hz,L_dBHL,P_dBHL
250,20,30
500,22,32
1000,26,38
2000,32,45
4000,40,52
8000,50,59
```

## Instalace na macOS

Aplikace vyžaduje macOS 14.2 nebo novější. Univerzální sestavení funguje na Macích s čipy Apple Silicon i s procesory Intel.

### Homebrew

S nainstalovaným Homebrew spusť v Terminálu:

```sh
brew install --cask ondrejkaci-coder/tap/sluch-eq
```

Toto vydání má ad hoc podpis. Gatekeeper proto může i po instalaci přes Homebrew vyžádat potvrzení prvního spuštění. Po zablokovaném pokusu o otevření důvěryhodné kopie použij **Nastavení systému → Soukromí a zabezpečení → Přesto otevřít**.

### Ruční instalace z DMG

Stáhni `SluchEQ-1.10.20-ad-hoc.dmg` z vydání [Sluch EQ 1.10.20](https://github.com/ondrejkaci-coder/SluchEQ/releases/tag/v1.10.20). Otevři DMG a přetáhni aplikaci do složky **Aplikace**. Kontrolní součet je v souboru `SluchEQ-1.10.20-ad-hoc.dmg.sha256`.

### Ruční instalace ze ZIPu

1. Stáhni `SluchEQ.zip` a `SluchEQ.zip.sha256` ze stejného vydání v GitHub Releases. Ve složce se soubory ověř kontrolní součet.

   ```sh
   shasum -a 256 -c SluchEQ.zip.sha256
   ```

2. Rozbal ZIP a přetáhni **Sluch EQ.app** do **Aplikací**.
3. Pokud Gatekeeper aplikaci zablokuje, můžeš povolit její spuštění v Nastavení systému. Pokud důvěryhodné kopii chceš odstranit karanténu z Terminálu, příkaz odstraní rozšířené atributy tohoto balíčku včetně karantény.

   ```sh
   xattr -cr "/Applications/Sluch EQ.app"
   ```

## Podmínky použití

© 2026 Ondřej Kači. Všechna práva k vlastnímu kódu a původním materiálům Sluch EQ jsou vyhrazena.

Oficiální sestavení Sluch EQ si můžeš zdarma stáhnout, nainstalovat a používat pro vlastní nekomerční účely. To platí i při instalaci z oficiálního Homebrew tapu. Ostatním můžeš poslat odkaz na oficiální web nebo vydání.

Další kopírování, úpravy, zveřejňování, šíření, prodej a jiné komerční využití vlastního programu nebo jeho zdrojového kódu vyžadují předchozí písemný souhlas autora, pokud je nepovoluje zákon nebo [licenční podmínky](./LICENSE). Přivlastňování autorství a odstraňování autorských označení je zakázáno. Pro jiné použití kontaktuj Ondřeje Kačiho na ondrejkaci@gmail.com.

Profily a data třetích stran mají [vlastní podmínky a kredit](./THIRD_PARTY_NOTICES.md). Práva z těchto licencí a kogentní zákonná práva zůstávají zachována.
