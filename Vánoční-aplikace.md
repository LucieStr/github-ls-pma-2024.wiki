# Vánoční aplikace - android studio
Aplikace, která zobrazuje vánoční obrázky, posílá přání, zobrazuje přání a umožňuje přání mazat.

## Gradle Scripts
Do build.gradle.kts (Module:app) přidejte viewBinding.
``` 
  buildFeatures {
        viewBinding = true
    }
}
```

## 1 - Základní struktura aplikace
Do **activity_main.xml** přidejte ImageView a tlačítko.
Do drawable vložte 3 obrázky na vánoční téma (christmas_tree, santa_claus, gift)

```
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#D9ED3131">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:src="@drawable/christmas_tree" />

    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_below="@id/imageView"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="20dp"
        android:text="Změnit obrázek" />
</RelativeLayout>
```

Do souboru **MainActivity.kt** vložte kód, pro zobrazování obrázků a změny obrázků po kliku na tlačítko.
```
package com.example.christmasapp;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.ImageView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private ImageView christmasImage;
    private int currentImageIndex = 0;
    private int[] images = {R.drawable.christmas_tree, R.drawable.santa_claus, R.drawable.gift};

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        christmasImage = findViewById(R.id.christmasImage);
        Button changeImageButton = findViewById(R.id.changeImageButton);

        changeImageButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                currentImageIndex = (currentImageIndex + 1) % images.length;
                christmasImage.setImageResource(images[currentImageIndex]);
            }
        });
    }
}
```
## 2 - Vánoční přání, tlačítko dopis byl poslán
Přidejte do souboru **activity_main.xml** EditText pro napsání přání a jména. Poté přidejte tlačítko, které odešle přání Ježíškovi. 
```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:background="#D9ED3131"
    android:padding="16dp">

    <ImageView
        android:id="@+id/christmasImage"
        android:layout_width="wrap_content"
        android:layout_height="332dp"
        android:contentDescription="Christmas Tree"
        android:src="@drawable/christmas_tree" />


    <Button
        android:id="@+id/changeImageButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Změnit obrázek"
        android:layout_marginTop="16dp"
        android:backgroundTint="#B20000"/>

    <EditText
        android:id="@+id/christmasWishEditText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Napište své vánoční přání"
        android:layout_marginTop="16dp"
        android:backgroundTint="#FFFFFF"
        android:textColor="#FFFFFF" />
    <EditText
        android:id="@+id/senderNameEditText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Zadej tvoje jméno"
        android:layout_marginTop="16dp"
        android:backgroundTint="#FFFFFF"
        android:textColor="#FFFFFF" />
 <Button
        android:id="@+id/sendWishButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Poslat Ježíškovi"
        android:layout_marginTop="16dp"
        android:backgroundTint="#B20000"/>

</LinearLayout>
```
Upravte **MainActivity.kt**. Přidejte možnost napsání vánočního přání a tlačítko pro odeslání. Po odeslání se zobrazí Snackbar s potvrzením, že byl dopis poslán a přidejte kontrolu, jestli jsou vyplněna obě pole.  
```
package com.example.myapp016avanocniappka

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.ImageView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.google.android.material.snackbar.Snackbar

class MainActivity : AppCompatActivity() {
    private lateinit var christmasImage: ImageView
    private lateinit var changeImageButton: Button
    private lateinit var christmasWishEditText: EditText
    private lateinit var senderNameEditText: EditText
    private lateinit var sendWishButton: Button
    private val images = listOf(
        R.drawable.christmas_tree,
        R.drawable.santa_claus,
        R.drawable.gift
    )
    private var currentImageIndex = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        christmasImage = findViewById(R.id.christmasImage)
        changeImageButton = findViewById(R.id.changeImageButton)
        christmasWishEditText = findViewById(R.id.christmasWishEditText)
        senderNameEditText = findViewById(R.id.senderNameEditText)
        sendWishButton = findViewById(R.id.sendWishButton)

        changeImageButton.setOnClickListener {
            currentImageIndex = (currentImageIndex + 1) % images.size
            christmasImage.setImageResource(images[currentImageIndex])
        }

        sendWishButton.setOnClickListener {
            val wish = christmasWishEditText.text.toString()
            val senderName = senderNameEditText.text.toString()
            if (wish.isNotEmpty() && senderName.isNotEmpty()) {
                Snackbar.make(it, "Dopis byl poslán", Snackbar.LENGTH_LONG).show()
                christmasWishEditText.text.clear()
                senderNameEditText.text.clear()
            } else {
                Toast.makeText(this, "Napište své vánoční přání a jméno odesílatele", Toast.LENGTH_SHORT).show()
            }
        }
    }
}
```
## 3 - Ukládání přání 
Upravte **MainActivity.kt**. Přidejte ukládání přání do souboru prani.txt.
```
package com.example.myapp016avanocniappka

import android.content.Intent
import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.ImageView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.google.android.material.snackbar.Snackbar
import java.io.File
import java.io.FileOutputStream
import java.io.OutputStreamWriter

class MainActivity : AppCompatActivity() {
    private lateinit var christmasImage: ImageView
    private lateinit var changeImageButton: Button
    private lateinit var christmasWishEditText: EditText
    private lateinit var senderNameEditText: EditText
    private lateinit var sendWishButton: Button
    private lateinit var viewWishesButton: Button
    private val images = listOf(
        R.drawable.christmas_tree,
        R.drawable.santa_claus,
        R.drawable.gift
    )
    private var currentImageIndex = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        christmasImage = findViewById(R.id.christmasImage)
        changeImageButton = findViewById(R.id.changeImageButton)
        christmasWishEditText = findViewById(R.id.christmasWishEditText)
        senderNameEditText = findViewById(R.id.senderNameEditText)
        sendWishButton = findViewById(R.id.sendWishButton)
        viewWishesButton = findViewById(R.id.viewWishesButton)

        changeImageButton.setOnClickListener {
            currentImageIndex = (currentImageIndex + 1) % images.size
            christmasImage.setImageResource(images[currentImageIndex])
        }

        sendWishButton.setOnClickListener {
            val wish = christmasWishEditText.text.toString()
            val senderName = senderNameEditText.text.toString()
            if (wish.isNotEmpty() && senderName.isNotEmpty()) {
                saveWishToFile(wish, senderName)
                Snackbar.make(it, "Dopis byl poslán", Snackbar.LENGTH_LONG).show()
                christmasWishEditText.text.clear()
                senderNameEditText.text.clear()
            } else {
                Toast.makeText(this, "Napište své vánoční přání a jméno odesílatele", Toast.LENGTH_SHORT).show()
            }
        }


    private fun saveWishToFile(wish: String, senderName: String) {
        try {
            val file = File(filesDir, "prani.txt")
            val fileOutputStream = FileOutputStream(file, true)
            val outputStreamWriter = OutputStreamWriter(fileOutputStream)
            outputStreamWriter.append("Přání: $wish\nOd: $senderName\n\n")
            outputStreamWriter.close()
            fileOutputStream.close()
        } catch (e: Exception) {
            e.printStackTrace()
        }
    }
}
```

## 4 - Zobrazení přání a mazání
Přidejte do **activity_main.xml** tlačítko pro zobrazení přání.
```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:background="#D9ED3131"
    android:padding="16dp">

    <ImageView
        android:id="@+id/christmasImage"
        android:layout_width="wrap_content"
        android:layout_height="332dp"
        android:contentDescription="Christmas Tree"
        android:src="@drawable/christmas_tree" />


    <Button
        android:id="@+id/changeImageButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Změnit obrázek"
        android:layout_marginTop="16dp"
        android:backgroundTint="#B20000"/>

    <EditText
        android:id="@+id/christmasWishEditText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Napište své vánoční přání"
        android:layout_marginTop="16dp"
        android:backgroundTint="#FFFFFF"
        android:textColor="#FFFFFF" />
    <EditText
        android:id="@+id/senderNameEditText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Zadej tvoje jméno"
        android:layout_marginTop="16dp"
        android:backgroundTint="#FFFFFF"
        android:textColor="#FFFFFF" />

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginTop="16dp">

        <Button
        android:id="@+id/sendWishButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Poslat Ježíškovi"
        android:layout_marginTop="16dp"
        android:backgroundTint="#B20000"/>

        <Button
            android:id="@+id/viewWishesButton"
            android:layout_width="156dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:backgroundTint="#B20000"
            android:text="Zobrazit přání" />
    </LinearLayout>
</LinearLayout>

```
Vytvořte novou Empty Activity **ViewWishesActivity.kt**.
Přidejte do souboru **activity_view_wishes.xml** TextView a tlačítko pro mazání přání.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    android:background="#D9ED3131">

    <TextView
        android:id="@+id/wishesTextView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textColor="#FFFFFF"
        android:layout_marginTop="16dp"/>

    <Button
        android:id="@+id/clearWishesButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vymazat všechna přání"
        android:layout_marginTop="16dp"
        android:backgroundTint="#B20000"/>
</LinearLayout>

```
Upravte soubor **ViewWishesActivity.kt**
```
package com.example.myapp016avanocniappka

import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import java.io.File
import java.io.FileInputStream
import java.io.FileOutputStream
import java.io.InputStreamReader

class ViewWishesActivity : AppCompatActivity() {


    private lateinit var wishesTextView: TextView
    private lateinit var clearWishesButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_view_wishes)

        wishesTextView = findViewById(R.id.wishesTextView)
        clearWishesButton = findViewById(R.id.clearWishesButton)

        val wishes = readWishesFromFile()
        wishesTextView.text = wishes

        clearWishesButton.setOnClickListener {
            clearWishes()
            wishesTextView.text = ""
            Toast.makeText(this, "Všechna přání byla vymazána", Toast.LENGTH_SHORT).show()
        }
    }


    private fun readWishesFromFile(): String {
        return try {
            val file = File(filesDir, "prani.txt")
            val fileInputStream = FileInputStream(file)
            val inputStreamReader = InputStreamReader(fileInputStream)
            val content = inputStreamReader.readText()
            inputStreamReader.close()
            fileInputStream.close()
            content
        } catch (e: Exception) {
            e.printStackTrace()
            "Nepodařilo se načíst přání."
        }
    }
    private fun clearWishes() {
        try {
            val file = File(filesDir, "prani.txt")
            val fileOutputStream = FileOutputStream(file)
            fileOutputStream.write("".toByteArray())
            fileOutputStream.close()
        } catch (e: Exception) {
            e.printStackTrace()
        }
    }
}
```
Přidejte do **MainActivity.kt** aktivitu ViewWishesActivity, která načte a zobrazí obsah souboru prani.txt.
```
        viewWishesButton.setOnClickListener {
            val intent = Intent(this, ViewWishesActivity::class.java)
            startActivity(intent)
        }
    }
```