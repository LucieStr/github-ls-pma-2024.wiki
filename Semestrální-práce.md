# Knihovna s Cloud databází

Gradle
compileSdk = 35
viewBinding = true


activity_main, drawable: add
 <?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <!-- RecyclerView for displaying the list of tasks -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewTasks"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@+id/fabAddTask"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:padding="8dp"
        tools:listitem="@layout/book" />

    <!-- FloatingActionButton for adding a new task -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabAddTask"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_margin="16dp"
        android:contentDescription="Add Task"
        android:src="@drawable/baseline_add_24"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>


book.xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="8dp">

    <!-- Název knihy -->

    <!-- Autor -->
    <TextView
        android:id="@+id/tvBookName"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:text="Název"
        android:textSize="16sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintEnd_toStartOf="@id/cbBookTaken"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.0" />

    
    <TextView
        android:id="@+id/tvAutor"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Autor"
        android:textSize="16sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="1.0"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView
        android:id="@+id/tvType"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="164dp"
        android:text="Žánr"
        android:textSize="16sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="1.0" />

    <TextView
        android:id="@+id/tvPlace"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="56dp"
        android:text="Místo"
        android:textSize="16sp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <CheckBox
        android:id="@+id/cbBookTaken"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zabraná"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />
</androidx.constraintlayout.widget.ConstraintLayout>
Library - data class 
    val id: String = "", // Identifikátor knihy (pro Firestore)
    var name: String = "" , // Název knihy
    var autor: String = "", //jméno autora
    var place: String = "", //místo, kde se nachází kniha
    var zanr: String = "" //žánr knihy


BookList

MainActivity
package com.example.semproject

import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.semproject.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private val books = mutableListOf<Library>()
    private lateinit var bookList: BookList

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        bookList = BookList(books) { book -> updateBook(book)}

        binding.recyclerViewBooks.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewBooks.adapter = bookList

        loadBooks()
    }

    private fun loadBooks() {
        books.add(Library("1","Velmi anglická vražda","Verity Bright","Lucie","Detektivka",false))
    }

    private fun updateBook(book: Library) {
            // Tady později napojíme Firestore update
            println("Task updated: ${book.name}, completed: ${book.isTaken}")
    }
}


MainActivity

    private fun showAddBookDialog() {
        val builder = AlertDialog.Builder(this)
        builder.setTitle("Přidat knihu")

        val input = EditText(this)
        input.hint = "Název knihy"
        input.inputType = InputType.TYPE_CLASS_TEXT
        builder.setView(input)

        builder.setPositiveButton("Přidat") {_,_ ->
            val bookName = input.text.toString()
            if (bookName.isNotBlank()) {
                addBook(bookName)
            } else {
                Toast.makeText(this, "Kniha nemůže být bez názvu", Toast.LENGTH_SHORT).show()
            }

        }
        builder.setNegativeButton("Zrušit") { dialog, _ ->
            dialog.cancel()
        }

        builder.show()
        }

    private fun addBook(name: String) {
        val newBook = Library(
            id = (books.size + 1).toString(),
            name = name,
            autor = "",
            place = "",
            isTaken = false,
            type = ""
        )
        books.add(newBook)
        bookList.notifyItemInserted(books.size - 1)
    }