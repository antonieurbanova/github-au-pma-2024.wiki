# Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde jsou nejběžnější způsoby ukládání dat:

## SharedPreferences

* Ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference.
* Data jsou uložena ve formátu XML a dostupná v rámci celé aplikace.
* Hodí se pro malé množství dat, jako jsou nastavení uživatele, stavy přepínačů apod.
* Store private, primitive data in key-value pairs.
* save sensitive information that other apps shouldn't access
a little amount of data to keep and don’t want to use the internal storage
means you’ll have one key and the associated data or value will be stored depending on that key
to keep tiny and private data,

## Internal Storage
* app specific storage
* for app's use only
* either in dedicated directories within an internal storage volume or different dedicated directories within external storage
* to save sensitive information that other apps shouldn't access, data is also hidden from users)
* has limited space (for app-specific data only)



## External Storage


## SQLite
* example of a database

## Room Database
* store structured data in a private database using the Room persistence library
* save sensitive information that other apps shouldn't access

## Content Providers

## DataStore

## Cloud-based storage