## SharedPreferences
SharedPreferences je rozhraní v Android frameworku, které umožňuje ukládání a načítání jednoduchých dat ve formě párů klíč-hodnota. Je vhodné pro ukládání menších objemů dat, jako jsou uživatelské preference, nastavení nebo stav aplikace.

### Důležité informace:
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

Internal Storage v Androidu umožňuje aplikacím ukládat data přímo do souborového systému zařízení, což je ideální pro ukládání větších objemů dat nebo citlivějších informací. Data uložená tímto způsobem jsou k dispozici pouze aplikaci, která je vytvořila, což zajišťuje bezpečnost a integritu těchto dat.

### ****Důležité informace:
### Uložení dat:

Soubor se ukládá pomocí FileOutputStream.

Data se zapisují jako binární nebo textový obsah.

### Načtení dat:

Soubor se načítá pomocí FileInputStream.

Data se čtou jako binární nebo textový obsah.

### Správa souborů:

Soubory se obvykle ukládají do adresáře specifického pro aplikaci.

Pro práci se soubory lze používat standardní metody tříd File a FileOutputStream.
```
// Uložení dat
String filename = "myfile";
String fileContents = "Hello, World!";
FileOutputStream fos = openFileOutput(filename, Context.MODE_PRIVATE);
fos.write(fileContents.getBytes());
fos.close();

// Načtení dat
FileInputStream fis = openFileInput(filename);
InputStreamReader isr = new InputStreamReader(fis);
BufferedReader bufferedReader = new BufferedReader(isr);
StringBuilder sb = new StringBuilder();
String line;
while ((line = bufferedReader.readLine()) != null) {
    sb.append(line);
}
String fileContent = sb.toString();
fis.close();
```

## External Storage

## SQLite

## Room Database

## Content Providers

## DataStore

## Cloud-based storage