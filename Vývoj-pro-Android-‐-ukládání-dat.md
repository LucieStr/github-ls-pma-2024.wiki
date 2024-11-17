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
Content Providers v Androidu jsou komponenty, které umožňují aplikacím sdílet data s jinými aplikacemi. Jsou ideální pro poskytování dat mezi různými aplikacemi nebo mezi různými částmi jedné aplikace. Používají URI (Uniform Resource Identifiers) k identifikaci dat, které aplikace chtějí sdílet nebo načíst.

### Důležité informace:
### Definice Content Provideru:

Content Provider je definován třídou, která rozšiřuje ContentProvider.

Musí implementovat metody pro vkládání, aktualizaci, načítání a mazání dat.
```
class MyContentProvider : ContentProvider() {
    companion object {
        const val AUTHORITY = "com.example.myprovider"
        val CONTENT_URI: Uri = Uri.parse("content://$AUTHORITY/mytable")
    }

    private lateinit var dbHelper: MyDatabaseHelper

    override fun onCreate(): Boolean {
        dbHelper = MyDatabaseHelper(context!!)
        return true
    }

    override fun query(
        uri: Uri, projection: Array<String>?, selection: String?,
        selectionArgs: Array<String>?, sortOrder: String?
    ): Cursor? {
        val db = dbHelper.readableDatabase
        return db.query("mytable", projection, selection, selectionArgs, null, null, sortOrder)
    }

    override fun insert(uri: Uri, values: ContentValues?): Uri? {
        val db = dbHelper.writableDatabase
        val id = db.insert("mytable", null, values)
        return ContentUris.withAppendedId(CONTENT_URI, id)
    }

    override fun update(uri: Uri, values: ContentValues?, selection: String?, selectionArgs: Array<String>?): Int {
        val db = dbHelper.writableDatabase
        return db.update("mytable", values, selection, selectionArgs)
    }

    override fun delete(uri: Uri, selection: String?, selectionArgs: Array<String>?): Int {
        val db = dbHelper.writableDatabase
        return db.delete("mytable", selection, selectionArgs)
    }

    override fun getType(uri: Uri): String? {
        return when (uriMatcher.match(uri)) {
            URI_CODE -> "vnd.android.cursor.dir/vnd.$AUTHORITY.mytable"
            else -> throw IllegalArgumentException("Unknown URI: $uri")
        }
    }
}
```

### URI a kontrakt:

Každý Content Provider je identifikován pomocí URI.

Obvykle se používá třída Contract, která definuje konstanty pro názvy URI a sloupců.
```
object MyContract {
    const val AUTHORITY = "com.example.myprovider"
    val CONTENT_URI: Uri = Uri.parse("content://$AUTHORITY/mytable")

    object MyTable {
        const val TABLE_NAME = "mytable"
        const val COLUMN_ID = "id"
        const val COLUMN_NAME = "name"
    }
}
```

### Zabezpečení a oprávnění:

Pro přístup k datům Content Provideru mohou být definována oprávnění.

Použití:
```
val contentValues = ContentValues().apply {
    put(MyContract.MyTable.COLUMN_NAME, "Sample Name")
}
val uri = contentResolver.insert(MyContract.CONTENT_URI, contentValues)

val cursor = contentResolver.query(MyContract.CONTENT_URI, null, null, null, null)
cursor?.let {
    while (it.moveToNext()) {
        val name = it.getString(it.getColumnIndexOrThrow(MyContract.MyTable.COLUMN_NAME))
        println(name)
    }
    it.close()
}
```

## DataStore
DataStore je moderní a výkonné úložiště pro ukládání dat v Androidu, které nahrazuje tradiční SharedPreferences. DataStore poskytuje lepší výkon, jednodušší API a je navrženo pro asynchronní operace, čímž minimalizuje potenciální blokování hlavního vlákna.

### Důležité informace:
### Typy DataStore:

Proto DataStore: Ukládá strukturovaná data ve formátu Protocol Buffers.
```
// Vytvoření Proto DataStore
val Context.protoDataStore: DataStore<UserPreferences> by dataStore(
    fileName = "user_prefs.pb",
    serializer = UserPreferencesSerializer
)

// Definice Protobuf zprávy a Serializeru
message UserPreferences {
    string example_field = 1;
}

// Serializer
object UserPreferencesSerializer : Serializer<UserPreferences> {
    override val defaultValue: UserPreferences = UserPreferences.getDefaultInstance()
    override suspend fun readFrom(input: InputStream): UserPreferences {
        return UserPreferences.parseFrom(input)
    }
    override suspend fun writeTo(t: UserPreferences, output: OutputStream) {
        t.writeTo(output)
    }
}

// Uložení hodnoty
suspend fun saveToProtoDataStore(context: Context, value: String) {
    context.protoDataStore.updateData { preferences ->
        preferences.toBuilder().setExampleField(value).build()
    }
}

// Načtení hodnoty
suspend fun readFromProtoDataStore(context: Context): String {
    val preferences = context.protoDataStore.data.first()
    return preferences.exampleField
}
```

Preferences DataStore: Ukládá jednoduché páry klíč-hodnota podobně jako SharedPreferences.
```
// Vytvoření Preferences DataStore
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")

// Definice klíčů
val EXAMPLE_KEY = stringPreferencesKey("example_key")

// Uložení hodnoty
suspend fun saveToDataStore(context: Context, value: String) {
    context.dataStore.edit { preferences ->
        preferences[EXAMPLE_KEY] = value
    }
}

// Načtení hodnoty
suspend fun readFromDataStore(context: Context): String? {
    val preferences = context.dataStore.data.first()
    return preferences[EXAMPLE_KEY]
}
```


### Vytvoření DataStore:

Použití DataStoreFactory pro vytvoření instancí DataStore.

DataStore je konfigurováno pomocí kontextu aplikace a názvu souboru.

### Uložení a načítání dat:

Operace jsou asynchronní pomocí Kotlin coroutines.

K uložení a načítání dat se používají suspend funkce.


## Cloud-based storage
Cloudové úložiště umožňuje ukládání dat na vzdálené servery, které jsou přístupné přes internet, což poskytuje škálovatelnost, redundanci a snadný přístup. To je zvláště užitečné pro mobilní aplikace, protože umožňuje synchronizaci dat napříč více zařízeními a uživateli. Zde jsou některá populární cloudová úložiště spolu s příklady v Kotlinu:

Firebase Cloud Firestore
Firestore je flexibilní a škálovatelná databáze pro mobilní, webový a serverový vývoj od Firebase a Google Cloud Platform.

### Přidání zavislostí
```
dependencies {
    implementation 'com.google.cloud:google-cloud-storage:1.113.16'
}
```
### Uložení a načtení dat
```
val storage = StorageOptions.getDefaultInstance().service
val bucketName = "my-bucket"
val objectName = "my-object"

// Uložení dat
val blobId = BlobId.of(bucketName, objectName)
val blobInfo = BlobInfo.newBuilder(blobId).build()
storage.create(blobInfo, "Hello, Cloud Storage!".toByteArray())

// Načtení dat
val blob = storage.get(BlobId.of(bucketName, objectName))
val content = String(blob.getContent())
Log.d(TAG, content)
```