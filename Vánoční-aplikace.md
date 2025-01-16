# Co aplikace umí?

Aplikace je virtuálním adventním kalendářem! Zobrazuje 24 políček. Zprvu jsou všechna políčka zavřená. Kliknutím je uživatel může otevřít a zobrazit čokoládu, kterou kliknutím vezme do ruky, čímž spustí Snackbar, který umožňuje rozhodnutí čokoládu sníst. Pokud uživatel čokoládu sní, upozorní ho na to Toast, čokoláda zmizí a políčko zůstane otevřené. Aplikace si stavy políček pamatuje díky SharedPreferences.

# Walkthrough
## Základní layout - activity_main.xml

Vytvoříme zelené (`android:background="#008000"`) pozadí, na kterém se budou zobrazovat políčka.
```
<GridLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:background="#008000"
    android:padding="16dp"
    android:id="@+id/calendar_layout"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:columnCount="4"
    android:rowCount="6"
    android:orientation="horizontal"
    android:layout_margin="8dp" />
```
Využijeme k tomu GridLayout - kontejner, který umožní uspořádat jednotlivé položky (dny v kalendáři) do mřížky s pevně definovaným počtem sloupců (`columnCount="4"`) a řádků (`rowCount="6"`). Jelikož máme 24 políček, rozdělíme je do 6 řádků o 4 políčkách.

## Ikona čokolády
Ikonku čokolády (ideálně s průhledným pozadím) uložíme pod názvem ic_chocolate.png do složky `app/res/drawable`.

## Vykreslení políček
Na GridLayout v activity_main.xml se odkazujeme pomocí jeho id - calendar_layout.
```
val calendarLayout = findViewById<GridLayout>(R.id.calendar_layout)
```
Jednotlivá políčka vykreslíme přímo v MainActivity.kt v metodě onCreate. Pomocí metody for očíslujeme jednotlivá políčka, pro které stanovíme přesné rozměry a červenou barvu pozadí.
```
for (day in 1..24) {
      val dayView = FrameLayout(this).apply {
             setBackgroundColor(Color.RED)
             layoutParams = GridLayout.LayoutParams().apply {
                    width = 200
                    height = 200
                    setMargins(25, 8, 8, 8)
                }
            }
```
Takto vypadá políčko ve stavu, kdy je otevřené a čokoláda je snězená. Ve výchozím stavu (tedy když je zavřené) musí navíc obsahovat text, který se mění podle toho, o které políčko se jedná. Čísla jsou vygenerována pomocí smyčky `for` (v kódu výše), která rovnou definuje proměnnou `day`.
```
val dayTextView = TextView(this).apply {
             text = day.toString()
             setTextColor(Color.WHITE)
             textSize = 18f
             gravity = Gravity.CENTER
             layoutParams = FrameLayout.LayoutParams(
             FrameLayout.LayoutParams.MATCH_PARENT,
             FrameLayout.LayoutParams.MATCH_PARENT
             )
         }
```
Posledním možným vzhledem políčka je mezistav, který může nastat, když uživatel otevře políčko, ale nesní čokoládu. Políčko připravíme následovně.
```
val chocolateImageView = ImageView(this).apply {
           setImageDrawable(null) // Prázdné, pokud není otevřeno
                visibility = View.GONE // Skryté čokoláda
                layoutParams = FrameLayout.LayoutParams(
                    FrameLayout.LayoutParams.MATCH_PARENT,
                    FrameLayout.LayoutParams.MATCH_PARENT
                ).apply {
                    setMargins(16, 16, 16, 16)
                }
            }
```
## Custom Toast
Vzhled Toastu si customizujeme vytvořením .xml souboru v `app/res/layout`. Pro tento účel nám postačí jednoduchý LinearLayout. Přímo v LinearLayout zvolíme barvu pozadí, v TextView upravíme obsah a vzhled textu Toastu a do ImageView vložíme ikonu čokolády.
```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    ...
    android:background="#FF0000"
    android:padding="8dp">

    <ImageView
        android:layout_width="32dp"
        android:layout_height="32dp"
        android:src="@drawable/ic_chocolate" />

    <TextView
        ...
        android:layout_marginStart="8dp"
        android:layout_marginTop="7dp"
        android:text="Mňam mňam!"
        android:textColor="#000000"
        android:paddingRight="15dp"/>
</LinearLayout>
```
## Logika aplikace
Nyní můžeme vydefinovat logiku pro kliknutí na políčka, zobrazení Snackbaru a Toastu a ukládání dat do SharedPreferences.
Vytvořime si proměnou
```
val state = sharedPreferences.getString("day_$day", "closed")
            when (state) {
                "open" -> {
                    chocolateImageView.setImageResource(R.drawable.ic_chocolate)
                    chocolateImageView.visibility = View.VISIBLE
                    dayTextView.text = "" // Číslo zmizí
                }
                "eaten" -> {
                    chocolateImageView.setImageDrawable(null)
                    chocolateImageView.visibility = View.GONE
                    dayTextView.text = "" // Prázdné políčko
                }
            }
```

Určíme co se bude dít po kliknutí na políčko.
`dayView.setOnClickListener {`



                val currentState = sharedPreferences.getString("day_$day","closed")

                when (currentState) {
                    "closed" -> {
                        Snackbar.make(calendarLayout, "Bereš do ruky čokoládu z $day. dne.", Snackbar.LENGTH_INDEFINITE)
                            .setAction("Sníst!") {
                                Toast(this@MainActivity).apply {
                                    duration = Toast.LENGTH_SHORT
                                    view = layoutInflater.inflate(R.layout.toast_custom, null)
                                    show()
                                }
                                editor.putString("day_$day", "eaten").apply()
                                chocolateImageView.setImageDrawable(null)
                                chocolateImageView.visibility = View.GONE
                                dayTextView.text = "" // Prázdné políčko po snědení
                            }.show()

                        editor.putString("day_$day", "open").apply()
                        dayTextView.text = "" // Číslo zmizí po otevření
                        chocolateImageView.setImageResource(R.drawable.ic_chocolate)
                        chocolateImageView.visibility = View.VISIBLE
                    }
                    "open" -> {
                        Snackbar.make(calendarLayout, "Bereš do ruky čokoládu z $day. dne.", Snackbar.LENGTH_INDEFINITE)
                            .setAction("Sníst!") {
                                Toast(this@MainActivity).apply {
                                    duration = Toast.LENGTH_SHORT
                                    view = layoutInflater.inflate(R.layout.toast_custom, null)
                                    show()
                                }
                                editor.putString("day_$day", "eaten").apply()
                                chocolateImageView.setImageDrawable(null)
                                chocolateImageView.visibility = View.GONE
                                dayTextView.text = "" // Prázdné políčko po snědení
                            }.show()
                    }
                }
            }

            dayView.addView(chocolateImageView) // Přidání čokolády
            dayView.addView(dayTextView)       // Přidání čísla dne
            calendarLayout.addView(dayView)    // Přidání políčka do GridLayout
        }
    }
}
```