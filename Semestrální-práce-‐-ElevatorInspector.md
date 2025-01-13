# Záměr
_Aplikace pro monitorování odborných zkoušek (OZ) a odborných prohlídek (OP) výtahů na různých adresách pro správce výtahů. Aplikace bude mít databázi a kalendář a bude evidovat OZ a OP na jednotlivých adresách a připomínat nadcházející termíny. Součástí bude formulář pro zadání nových adres (výtahů) a formulář pro proběhlé OZ/OP. Také bude mít schopnost reagovat na pozdě provedené OZ/OP (výpočet nových termínů)._

# Základní struktura projektu

Struktura projektu byla vytvořena pomocí navigace a fragmentů.

V dokumentu build.gradle.kts na úrovni aplikace přidáme závislost pro potřebné knihovny.
```
dependencies {
    implementation(libs.androidx.navigation.fragment.ktx)
    implementation(libs.androidx.navigation.ui.ktx)
}
```
Povolíme viewBinding pro fragmenty.

```android {
    viewBinding {
        enable = true
    }
}
```

Vytvoříme .kt (pro definování logiky) a .xml (pro definováni vzhledu) soubor pro každý plánovaný fragment.

V případě ElevatorInpsector se jedná o 4 fragmenty.

1. Homefragment - Homefragment.kt, fragment_home.xml

1. AddElevatorFragment - AddElevatorFragment.kt, fragment_add_elevator.xml

1. AddInspectionFragment - AddInspectionFragment.kt, fragment_add_inspection.xml

1. CalendarFragment - CalendarFragment.kt, fragment_calendar.kt 

Soubory .kt pro fragmenty mimo HomeFragment prozatím naplníme základním kódem, který pouze pomocí metody inflate vytvoří uživatelské rozhraní dle .xml souboru.
Příklad kódu pro fragment AddElevatorFragment:

```
class AddElevatorFragment : Fragment() { override fun onCreateView(
    inflater: LayoutInflater, container: ViewGroup?,
    savedInstanceState: Bundle?
): View? {
    return inflater.inflate(R.layout.fragment_add_elevator, container, false)
   }
}
```
## MainActivity

Navigaci mezi fragmenty ovládá navController.

`private lateinit var navController: NavController`

Fragmenty spravované navigací se budou vykreslovat v NavHostFragment kontejneru.

```
val navHostFragment =
    supportFragmentManager.findFragmentById(R.id.nav_host_fragment) as NavHostFragment
navController = navHostFragment.navController
```

Dále budeme používat MaterialToolbar jako topAppBar, který propojíme s NavController a nastavíme jako akční panel reagující na navigační akce s metodou.

```val toolbar: MaterialToolbar = findViewById(R.id.topAppBar)
setSupportActionBar(toolbar)

val appBarConfiguration = AppBarConfiguration(navController.graph)
setupActionBarWithNavController(navController, appBarConfiguration)
```

Nastavíme navigaci z fragmentů zpět po kliknutí na ikonku "zpět" na akční liště.
```
override fun onSupportNavigateUp(): Boolean {
    return navController.navigateUp() || super.onSupportNavigateUp()
}
```

Ikonu tlačítka zpět lze customizovat - např. zvolit svou vlastní ikonu, v tomto případě ic_back vloženou do složky drawable. Ikona se zobrazuje pouze v případě, že se nenacházíme na HomeFragment.

```
navController.addOnDestinationChangedListener { _, destination, _ ->
     if (destination.id != R.id.homeFragment) {
         toolbar.navigationIcon = ContextCompat.getDrawable(this, R.drawable.ic_back)
     } else {
         toolbar.navigationIcon = null
    }
}
```

ConstraintLayout v activity_main.xml obsahuje dvě části - MaterialToolBar (id topAppBar), tedy horní akční lištu a FragmentContainerView (id nav_host_fragment) - kontejner, který vykreslí obsah dle definicí v nav_graph.xml.

```
app:navGraph="@navigation/nav_graph"/>
```
## nav_graph.xml

Soubor definuje navigační graf a tedy celou strukturu aplikace - fragmenty a přechody mezi nimi. Je uložen ve složce navigation. Lze v něm mimo jiné měnit ikonu, pozadí nebo text navigace v HomeFragment.

```
 <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.elevatorinspector.HomeFragment"
        android:label="Elevator Inspector"
        android:background="@color/background"
        app:navigationIcon="@drawable/ic_menu"
        tools:layout="@layout/fragment_home">
</fragment>
```

Vydefinujeme zde akce, tedy navigační přechody z HomeFragment na zbylé tři fragmenty. Tyto akce později přiřadíme k jednotlivým tlačítkům na úvodní obrazovce.
```
<action
    android:id="@+id/action_to_addElevator"
    app:destination="@id/addElevatorFragment" />
<action
    android:id="@+id/action_to_addInspection"
    app:destination="@id/addInspectionFragment" />
<action
    android:id="@+id/action_to_calendar"
    app:destination="@id/calendarFragment" />
```
Jednotlivé fragmenty zde musíme pro vydefinovat. Label určí, jak bude fragment nazvaný v navigaci (jaký text se zobrazí po přechodu na daný fragment v TopAppBar).
```
<fragment
    android:id="@+id/calendarFragment"
    android:name="com.example.elevatorinspector.CalendarFragment"
    android:label="Zobrazit kalendář"
    tools:layout="@layout/fragment_calendar" />
```

## HomeFragment

V HomeFragment.kt vytvoříme logiku pro odkazy na ostatní fragmenty. Logika opět vykreslí uživatelské rozhraní metodou inflater a pomocí setOnClickListener a findNavController nastaví přechod na jiný fragment kliknutím na příslušné tlačítko. Využíváme zde akce vydefinované v nav_graph.xml.

```
class HomeFragment : Fragment() {
    private var _binding: FragmentHomeBinding? = null
    private val binding get() = _binding!!
    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        // Inflate layout
        _binding = FragmentHomeBinding.inflate(inflater, container, false)
        val root: View = binding.root
        // Nastavení kliknutí na tlačítka a navigace
        binding.btnAddElevator.setOnClickListener {
            findNavController().navigate(R.id.action_to_addElevator)
        }
        binding.btnAddInspection.setOnClickListener {
            findNavController().navigate(R.id.action_to_addInspection)
        }
        binding.btnCalendar.setOnClickListener {
            findNavController().navigate(R.id.action_to_calendar)
        }
        binding.btnElevatorList.setOnClickListener {
            findNavController().navigate(R.id.action_to_elevatorList)
        }
        return root
    }
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

fragment_home.xml pak určuje vzhled domovské stránky. Naše domovská stránka obsahuje text vyzývající uživatele k výběru činnosti, což je provedeno kliknutím na tlačítko, které uživatele přesměruje na jeden ze tří fragmentů. Využíváme ConstraintLayout a v něm TextView a 3x Button. ID tlačítek musí odpovídat těm, které byly použity v souboru .kt.

```
<Button
        android:id="@+id/btnAddElevator"
/>
```
# AddElevatorFragment

Jedná se o logicky nejjednodušší fragment. Obsahuje formulář, který uživatel vyplní. Data se musí propsat do databáze. Vybrán byl Cloud Firestore.

Vytvořenou databázi propojíme s projektem. Stáhneme soubor google-services.json a vložíme ho do složky app. Do souboru build.gradle na úrovni projektu vložíme závislost pro Google services.
```
plugins {
id("com.google.gms.google-services") version "4.4.2" apply false
}
```

Do souboru build.gradle na úrovni aplikace vložíme další potřebné závislosti.

```
dependencies {
  implementation(platform("com.google.firebase:firebase-bom:33.7.0"))
  implementation("com.google.firebase:firebase-analytics")
  implementation("com.google.firebase:firebase-firestore")
}
```
K databázi, konkrétně ke kolekci vytahy, se připojíme pomocí níže uvedeného kódu.
```
private val db = FirebaseFirestore.getInstance()
val vytahyRef = db.collection("vytahy")
```
Formulář připravíme v souboru fragment_add_elevator.xml. ConstraintLayout obsahuje TextView pro zobrazení popisu pole, které je vždy následováno políčkem pro uživatelský vstup.
Pro proměnné typu String a Number používáme EditText. Vstup můžeme rovnou omezit na čísla - např.:

```
<EditText
    android:inputType="number"
```
nebo konkrétní sadu znaků, např.:

```
<EditText
    android:digits="0123456789/"
```
V případě proměnné "

V případě, že chceme, aby uživatel zadal datum výběrem přímo z kalendáře, omezíme vstup úplně.

```
<EditText
    android:id="@+id/etPrvniOZOP"
    android:inputType="none"
```
Kalendář nastavíme v souboru .kt, kde vytvoříme funkci setupDatePicker, kterou na pole EditText namapujeme pomocí jeho id (etPrvniOZOP). Využijeme importované třídy DatePickerDialog.

```
private fun setupDatePicker() {
        val etPrvniOZOP = binding.etPrvniOZOP

        etPrvniOZOP.setOnClickListener {
            val calendar = Calendar.getInstance()
            val year = calendar.get(Calendar.YEAR)
            val month = calendar.get(Calendar.MONTH)
            val day = calendar.get(Calendar.DAY_OF_MONTH)

            // Zobrazení DatePickerDialog
            DatePickerDialog(
                requireContext(),
                { _, selectedYear, selectedMonth, selectedDay ->
                    // Nastavení vybraného data do EditText
                    val formattedDate = String.format("%04d-%02d-%02d", selectedYear, selectedMonth + 1, selectedDay)
                    etPrvniOZOP.setText(formattedDate)
                },
                year,
                month,
                day
            ).show()
        }
    }
```
Pro výběr ze dvou možností využijeme Spinner.

```<Spinner
        android:entries="@array/druh_vytahu"
```

Možnosti jsou definovány v souboru strings.xml ve složce values.

```
 <string-array name="druh_vytahu">
            <item>Osobní</item>
            <item>Jídelní</item>
        </string-array>
```

Na závěr máme v souboru fragment_add_elevator.xml Button btnSaveElevator, na který budeme mapovat akci uložení údajů o výtahu. V souboru .kt je to provedeno následovně
```
binding.btnSaveElevator.setOnClickListener {
            addElevatorToFirestore()
}
```

Pro výběr si v souboru .kt vytvoříme vlastní logiku, která  









# Struktura databáze

## Kolekce "vytahy"
cisloPopisne (string)

nazev (string): Uživatelovo identifikátor výtahu. Musí být unikátní.


druh
"Osobní"
(string)


mesto
"PROSISSISMS"
(string)




patra
999
(number)


plannedOP
April 1, 2026 at 12:00:00 AM UTC+2
(timestamp)


plannedOZ
September 21, 2026 at 12:00:00 AM UTC+2
(timestamp)


prvniOZOP
January 1, 2025 at 12:00:00 AM UTC+1
(timestamp)


ulice
"PROSISMSM"
(string)


vaha
988


## Kolekce "prohlidky"



