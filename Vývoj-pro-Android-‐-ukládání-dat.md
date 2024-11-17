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
val sharedPreferences = getSharedPreferences("MyPrefs", MODE_PRIVATE)
val editor = sharedPreferences.edit()
editor.putString("key_name", "value")
editor.apply() // nebo editor.commit()

// Načtení hodnoty
val value = sharedPreferences.getString("key_name", "default_value")

// Smazání hodnoty
editor.remove("key_name")
editor.apply()

```


## Internal Storage

Internal Storage v Androidu umožňuje aplikacím ukládat data přímo do souborového systému zařízení, což je ideální pro ukládání větších objemů dat nebo citlivějších informací. Data uložená tímto způsobem jsou k dispozici pouze aplikaci, která je vytvořila, což zajišťuje bezpečnost a integritu těchto dat.

### Důležité informace:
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
val filename = "myfile"
val fileContents = "Hello, World!"
openFileOutput(filename, Context.MODE_PRIVATE).use {
    it.write(fileContents.toByteArray())
}

// Načtení dat
val fis = openFileInput(filename)
val content = fis.bufferedReader().use { it.readText() }

```

## External Storage

xternal Storage v Androidu umožňuje aplikacím ukládat data na vyměnitelná úložná zařízení, jako jsou SD karty nebo USB disky. Tato data mohou být přístupná i jinými aplikacemi nebo uživatelem prostřednictvím počítače.

### Důležité informace:
### Permission:

Pro přístup k externímu úložišti je potřeba definovat příslušné oprávnění v AndroidManifest.xml.

Od verze Android 6.0 (API level 23) je potřeba také runtime permission.

### Uložení dat:

Data se ukládají pomocí standardních tříd jako FileOutputStream.

Místo ukládání lze určit pomocí metod jako getExternalFilesDir() nebo Environment.getExternalStorageDirectory().

### Načtení dat:

Data lze načíst pomocí standardních tříd jako FileInputStream.

```
// Kontrola a žádost o oprávnění (pro runtime permission od Android 6.0)
if (ContextCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE)
        != PackageManager.PERMISSION_GRANTED) {
    ActivityCompat.requestPermissions(this, arrayOf(Manifest.permission.WRITE_EXTERNAL_STORAGE), 1)
}

// Uložení dat
val filename = "myfile.txt"
val fileContents = "Hello, External World!"
val file = File(getExternalFilesDir(null), filename)
file.writeText(fileContents)

// Načtení dat
val file = File(getExternalFilesDir(null), filename)
val content = file.readText()

```


## SQLite
SQLite je lehká a výkonná relační databáze, která je součástí Android SDK a umožňuje aplikacím uchovávat a spravovat strukturovaná data. Je ideální pro složitější datové operace, které přesahují možnosti jednoduchého ukládání párů klíč-hodnota nebo souborového systému.

### Důležité informace:
### Vytvoření databáze:

K vytvoření a správě databáze se používá SQLiteOpenHelper.

Metody onCreate() a onUpgrade() slouží k inicializaci a aktualizaci databáze.

### Vložení dat:

Data se do databáze vkládají pomocí metod jako insert(), update(), a delete().

Lze použít objekty typu ContentValues pro snadnější správu dat.

### Načtení dat:

Data se načítají pomocí dotazů v SQL jazyce prostřednictvím metod jako query(), rawQuery(), nebo pomocí Cursor.

### Transakce:

Pro zajištění konzistence dat je možné použít transakce.
```
class MyDatabaseHelper(context: Context) : SQLiteOpenHelper(context, DATABASE_NAME, null, DATABASE_VERSION) {
    override fun onCreate(db: SQLiteDatabase) {
        val createTable = "CREATE TABLE $TABLE_NAME (" +
                          "$COLUMN_ID INTEGER PRIMARY KEY AUTOINCREMENT, " +
                          "$COLUMN_NAME TEXT)"
        db.execSQL(createTable)
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS $TABLE_NAME")
        onCreate(db)
    }

    fun addData(name: String) {
        val db = writableDatabase
        val values = ContentValues().apply {
            put(COLUMN_NAME, name)
        }
        db.insert(TABLE_NAME, null, values)
        db.close()
    }

    fun getData(): Cursor {
        val db = readableDatabase
        return db.query(TABLE_NAME, null, null, null, null, null, null)
    }

    fun updateData(id: Int, name: String) {
        val db = writableDatabase
        val values = ContentValues().apply {
            put(COLUMN_NAME, name)
        }
        db.update(TABLE_NAME, values, "$COLUMN_ID = ?", arrayOf(id.toString()))
        db.close()
    }

    fun deleteData(id: Int) {
        val db = writableDatabase
        db.delete(TABLE_NAME, "$COLUMN_ID = ?", arrayOf(id.toString()))
        db.close()
    }

    companion object {
        const val DATABASE_NAME = "mydatabase.db"
        const val DATABASE_VERSION = 1
        const val TABLE_NAME = "mytable"
        const val COLUMN_ID = "id"
        const val COLUMN_NAME = "name"
    }
}
```


## Room Database

Room je persistence knihovna poskytovaná Androidem, která usnadňuje práci s databázemi SQLite. Nabízí abstrahování nad nízkoúrovňovými operacemi SQL, což zjednodušuje manipulaci s daty a podporuje udržování čisté architektury aplikace.

### Důležité informace:

### Definice Entit:

Každá entita (tabulka) je reprezentována třídou s anotací @Entity.

Každý atribut entity je mapován na sloupec v databázi s pomocí anotací jako @PrimaryKey, @ColumnInfo atd.
```
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val uid: Int = 0,
    @ColumnInfo(name = "first_name") val firstName: String,
    @ColumnInfo(name = "last_name") val lastName: String
)
```

### DAO (Data Access Object):

DAO je rozhraní, které obsahuje metody pro přístup k datům, anotované jako @Dao.

Metody v DAO jsou anotovány jako @Insert, @Update, @Delete, @Query.
```
@Dao
interface UserDao {
    @Insert
    fun insert(user: User)

    @Update
    fun update(user: User)

    @Delete
    fun delete(user: User)

    @Query("SELECT * FROM users WHERE uid = :userId")
    fun getUserById(userId: Int): User

    @Query("SELECT * FROM users")
    fun getAllUsers(): List<User>
}
```


### Room Database:

Hlavní třída databáze je anotována jako @Database a musí rozšiřovat RoomDatabase.

Poskytuje přístup k DAO.
```
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```
### Použití Room database
```
val db = Room.databaseBuilder(
    applicationContext,
    AppDatabase::class.java, "my-database"
).build()

val userDao = db.userDao()

// Vložení nového uživatele
val newUser = User(firstName = "John", lastName = "Doe")
userDao.insert(newUser)

// Načtení všech uživatelů
val allUsers = userDao.getAllUsers()
```


## Content Providers

## DataStore

## Cloud-based storage