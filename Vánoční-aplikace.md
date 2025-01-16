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
Jednotlivá políčka vykreslíme přímo v MainActivity.kt v metodě onCreate. Stanovíme pevné rozměry každého políčka a na pozadí dáme červenou barvu.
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
Když je políčko zavřené, musí obsahovat text (číslo políčka), který se mění podle toho, o které políčko se jedná. Čísla jsou vygenerována pomocí smyčky `for` (v kódu výše), která rovnou definuje proměnnou `day`.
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
Otevřené políčko musí být schopné nejen zobrazit obrázek čokolády, ale také ho schovat v případě, že je čokoláda snědena. Políčko připravíme tak, aby nám umožňovalo vykreslit oba stavy.
```
val chocolateImageView = ImageView(this).apply {
                setImageDrawable(null)
                visibility = View.GONE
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

### Vzhled políček
Inicializujeme SharedPreferences, které budeme moci upravovat.
```
sharedPreferences = getSharedPreferences("AdventCalendarPrefs", Context.MODE_PRIVATE)
val editor = sharedPreferences.edit()
```
Ze SharedPreferences načteme stav jednotlivých dnů. V případě, že klíč není nalezen, stav je nastaven na "closed".
```
val state = sharedPreferences.getString("day_$day", "closed")
```
Pokud je načtený stav políčka "open", víme, že políčko je otevřené a čokoláda nebyla snědena - do `chocolateImageView` tedy vložíme ikonu čokolády, kterou zviditelníme. Text v `dayTextView` nastavíme na prázdný řetězec.
```
when (state) {
             "open" -> {
             chocolateImageView.setImageResource(R.drawable.ic_chocolate)
             chocolateImageView.visibility = View.VISIBLE
             dayTextView.text = ""
             }
```
Stav "eaten" znamená, že políčko bylo otevřeno a čokoláda byla snědena. Nevložíme tak nic ani do `chocolateImageView` ani do `dayTextView`.
```
"eaten" -> {
          chocolateImageView.setImageDrawable(null)
          chocolateImageView.visibility = View.GONE
          dayTextView.text = ""
          }
```
`addView` je prvek `calendarLayout` a zároveň slouží jako kontejner pro `chocolateImageView` a `dayTextView`. Zaneseme tuto hierarchii do kódu.
```
            dayView.addView(chocolateImageView)
            dayView.addView(dayTextView)
            calendarLayout.addView(dayView)
```
### Po kliknutí
Určíme co se bude dít po kliknutí na políčko. To opět závisí na stavu políčka uloženého v SharedPreferences.
```
`dayView.setOnClickListener {
                val currentState = sharedPreferences.getString("day_$day","closed")
```
Pokud je políčko zavřené, umožníme uživateli na něj kliknout. Tím se zobrazí Snackbar s akcí "Sníst", která zobrazí náš Custom Toast.
```
               when (currentState) {
                    "closed" -> {
                        Snackbar.make(calendarLayout, "Bereš do ruky čokoládu z $day. dne.", Snackbar.LENGTH_INDEFINITE)
                            .setAction("Sníst!") {
                                Toast(this@MainActivity).apply {
                                    duration = Toast.LENGTH_SHORT
                                    view = layoutInflater.inflate(R.layout.toast_custom, null)
                                    show()
                                }
```
Nyní je čokoláda snědená a tuto změnu stavu je potřeba uložit do SharedPreferences.
```
editor.putString("day_$day", "eaten").apply()
```
Jak má vypadat políčko ve stavu "eaten" již víme.
```                             
chocolateImageView.setImageDrawable(null)
chocolateImageView.visibility = View.GONE
dayTextView.text = ""
}.show()
```
V případě, že uživatel akcí na Snackbaru nezobrazí Toast, je sice políčko otevřené, ale čokoláda zůstavá nesnědena. Uložíme tento stav do SharedPreferences a vykreslíme daný vzhled políčka.
```
editor.putString("day_$day", "open").apply()
dayTextView.text = ""
chocolateImageView.setImageResource(R.drawable.ic_chocolate)
chocolateImageView.visibility = View.VISIBLE
}
```
Ošetříme ještě situaci, kdy se uživatel chce později vrátit k políčku, které otevřel, ale nesnědl z něho čokoládu. Dodatečné snědení čokolády mu umožníme stejným způsobem jako v předchozím kódu.
```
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
                 dayTextView.text = ""
               }.show()
            }
         }
      }
```