# Vánoční aplikace - android studio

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

Do souboru MainActivity.kt vložte kód, pro zobrazování obrázků a změny obrázků po kliku na tlačítko.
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
