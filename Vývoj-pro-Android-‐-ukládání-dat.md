# Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde jsou nejběžnější způsoby ukládání dat:

## SharedPreferences
* ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference
* data jsou uložena ve formátu XML a dostupná v rámci celé aplikace
* hodí se pro malé množství dat, jako jsou nastavení uživatele, stavy přepínačů apod.
* vhodné pro citlivá data, ke kterým by ostatní aplikace něměly mít přístup

## DataStore
* moderní mechanismus pro ukládání klíč-hodnota dat nahrazující SharedPreferences (Preferences DataStore)
* bezpečnější a rychlejší než SharedPreferences
* vhodné pro ukládání jednoduchých nastavení, konfigurací, preferencí uživatelů jako klíč-hodnota (Preference DataStore) nebo složitějších nastaveni s hierarchickou strukturou jako protokol Protocol Buffers (Proto DataStore)
* asynchronní API (operace na pozadí neblokují hlavní vlákno - aplikace je plynulá)

## Internal Storage
* aplikaci specifické úložiště pouze pro její použití
* uloženo buďto v interním úložišti nebo vyhrazeném adresáři v externím úložišti
* vhodné pro citlivá data, ke kterým by ostatní aplikace něměly mít přístup
* data jsou také skryta před uživateli
* omezené místo

## External Storage
* externí úložiště mimo aplikaci
* přístupné uživatelům i jiným aplikacím
* vhodné pro data, která je potřeba sdílet s jinými aplikacemi
* přístupné uživateli přes správce soubor, data mohou být uživatelem smazána
* vyžaduje oprávněná `READ_EXTERNAL_STORAGE` a `WRITE_EXTERNAL_STORAGE`
* mnoho místa - lze použít pro velké soubory

## SQLite
* relační databáze vestavěná přímo v Androidu (běží na zařízení, nepotřebuje server)
* ukládání velkého množství strukturovaných dat v tabulkách
* umožňuje komplexní dotazování (SQL)
* komplikovanější správa než Room DB - nutnost psát manuální kód

## Room Database
* moderní knihovna z Jetpacku
* usnadňuje práci s DB (vhodné pro strukturovaná data)
> podporuje objektově-relační mapování (ORM) - převod dat mezi relační databází a objekty v Room (Entity)
> u velmi velkých databází omezený výkon (kvůli ORM overhead) - pak je lepší optimalizovat dotazy pomocí čistého SQL
> vytváří abstraktní vrstvu nad SQLite - využívá anotace pro definování tabulek a dotazů a automatickému generování kódu
* data uložena v interním úložišti - vhodné pro citlivá data, ke kterým by ostatní aplikace něměly mít přístup

## Content Providers
* mechanismus pro sdílení dat mezi aplikacemi
* používá URI (Uniform Resource Identifier), jednotný identifikáto reprezentující zdroj dat - strandardizovaný přístup k datům
* umožňuje jiným aplikacím s uděleným oprávněním bezpečně poskytovat data a přistupovat k nim
* komplexnější implementace

## Cloud-based storage
* cloudové úložiště (např. Firebase Realtime Database, Firestore, Google Drive)
* umožňuje synchronizaci dat mezi zařízeními, v reálném čase, data jsou dostupná odkudkoliv - vyžaduje ale připojení k internetu
* data jsou dostupná odkudkoliv
* umožňuje bezpečně data zálohovat
* při velkém objektu dat nákladné na provoz