## SharedPreferences
SharedPreferences je rozhraní v Android frameworku, které umožňuje ukládání a načítání jednoduchých dat ve formě párů klíč-hodnota. Je vhodné pro ukládání menších objemů dat, jako jsou uživatelské preference, nastavení nebo stav aplikace.

Důležité informace:
### Uložení hodnoty:

K ukládání hodnot se používá SharedPreferences.Editor.

Podporované datové typy: String, int, float, long, boolean.

Při ukládání je nutné zavolat metodu apply() nebo commit().

### Načtení hodnoty:

Data lze načítat přímo pomocí klíče.

Pokud klíč neexistuje, lze nastavit výchozí hodnotu.

### Smazání hodnoty:

Pro odstranění hodnoty se používá metoda remove().
```
// Uložení hodnoty
SharedPreferences sharedPreferences = getSharedPreferences("MyPrefs", MODE_PRIVATE);
SharedPreferences.Editor editor = sharedPreferences.edit();
editor.putString("key_name", "value");
editor.apply(); // nebo editor.commit();

// Načtení hodnoty
String value = sharedPreferences.getString("key_name", "default_value");

// Smazání hodnoty
editor.remove("key_name");
editor.apply();
```


## Internal Storage

## External Storage

## SQLite

## Room Database

## Content Providers

## DataStore

## Cloud-based storage