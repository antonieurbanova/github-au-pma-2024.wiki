# Záměr
_Aplikace pro monitorování odborných zkoušek (OZ) a odborných prohlídek (OP) výtahů na různých adresách pro správce výtahů. Aplikace bude mít databázi a kalendář a bude evidovat OZ a OP na jednotlivých adresách a připomínat nadcházející termíny. Součástí bude formulář pro zadání nových adres (výtahů) a formulář pro proběhlé OZ/OP. Také bude mít schopnost reagovat na pozdě provedené OZ/OP (výpočet nových termínů)._

# Struktura databáze

## Výtahy (`vytahy`)
**Název (`nazev`)**
Pro rychlou identifikaci záznamu. Neomezený String vstup. Je používán pro spojení s evidovanými prohlídkami, tedy záznamy v kolekci `prohlidky`.

**Adresa - ulice (`ulice`)**
Neomezený String vstup.

**Adresa - popisné číslo (`cisloPopisne`)**
String vstup omezen na čísla a znak /.

**Adresa - město (`cisloPopisne`)**
Neomezený String vstup.

**Druh výtahu (`druh`)**
Pomocí Spinner nabývá pouze String hodnot "Osobní" a "Jídelní".

**Počet pater(`patra`)**
Vstup pouze čísla - Number.

**Nosnost(`vaha`)**
Vstup pouze čísla - Number.

**Datum uvedení do provozu = Datum provedení první OZ a OP (`prvniOZOP`)**
Vstup uživatelem pomocí kalendáře. Datový typ Timestamp. Používá se pro výpočet plannedOP a plannedOZ zároveň s přidáním záznamu do databáze (viz níže).

**Datum další plánované OP (`plannedOP`)**
Vypočítá se bez vstupu uživatele zároveň s přidáním záznamu do databáze.  Datový typ Timestamp. V kalendáři indikováno tečkou žluté barvy. Pokud se jedná o Jídelní výtah, další plánovaná OP je za 6 měsíců. Pokud se jedná o Osobní výtah, další plánovaná OP je za 3 měsíce. Používá se pro výpočet hodnoty `vcas` u proběhlých OP, indikující, zda OP proběhla včas (před tímto datumem nebo dříve) nebo ne. Nová hodnota se počítá po proběhnutí OP, ale počítá se od původního datumu plánované OP. Proběhlá OP tedy spustí výpočet nového datumu, ale neovlivňuje ho. Z tohoto důvodu se přidává k proběhlé OP indikátor, zda proběhla včas nebo ne (pokud proběhne později, může se zdát, že další plánovaný datum OP je dříve než by měl).

**Datum další plánované OZ (`plannedOZ`)**
Vypočítá se bez vstupu uživatele zároveň s přidáním záznamu do databáze.  Datový typ Timestamp. V kalendáři indikováno tečkou žluté barvy. Pokud se jedná o Jídelní výtah, další plánovaná OZ je za 3 roky. Pokud se jedná o Osobní výtah, další plánovaná OZ je za 1 rok. Počítá se vždy od data poslední proběhlé OZ.

## Proběhlé OP a OZ (`prohlidky`)

**Výtah (`vytah`)**
Název (`název` ve `vytahy`) výtahu, ke kterému se OZ nebo OP vztahuje. Je vybrán (a tedy omezen) pomocí Spinneru. Stejný datový typ jak `název` ve `vytahy` (String).

**Datum (`datum`)**
Vstup uživatelem pomocí kalendáře. Datový typ Timestamp. Používá se pro výpočtu aktualizovaného pole `plannedOZ` ve `vytahy` a vypočet hodnoty indikátoru `vcas`.

**Jméno inspektora (`jmenoInspektora`)**
Neomezený String vstup.

**Jedná se o odbornou zkoušku (OZ) nebo prohlídku (OP)? (`prohlidkaTyp`)**
Pomocí Spinner nabývá pouze String hodnot "OP" a "OZ". Ovlivňuje výpočty aktualizací polí `plannedOP` a `plannedOZ` v kolekci `vytahy` a pole `vcas` (viz níže).

**Včas? (`vcas`)**
Datový typ Boolean (true/false). Vypočítá se bez vstupu uživatele zároveň s přidáním záznamu do databáze. U OZ je údaj irelevantní, proto je vždy nastaven na true. U OP je údaj vypočítán porovnáním `datum` s `plannedOP` v kolekci `vytahy`. Pokud je OP provedena včas (`vcas = true`) (nebo OZ defaultně), událost je v kalendáři indikována tečkou zelené barvy. Pokud je OP nebo OZ provedena pozdě (`vcas = false`), událost je v kalendáři indikována tečkou červené barvy.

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
K databázi, konkrétně ke kolekci `vytahy`, se připojíme pomocí níže uvedeného kódu.
```
private val db = FirebaseFirestore.getInstance()
val vytahyRef = db.collection("vytahy")
```
Formulář připravíme v souboru fragment_add_elevator.xml. ConstraintLayout obsahuje TextView pro zobrazení popisu pole, které je vždy následováno políčkem pro uživatelský vstup.
Pro proměnné typu String a Number používáme EditText. Vstup můžeme rovnou omezit například na čísla:

```
<EditText
    android:inputType="number"
```
nebo konkrétní sadu znaků:

```
<EditText
    android:digits="0123456789/"
```
V případě, že chceme, aby uživatel zadal datum výběrem přímo z kalendáře, omezíme vstup úplně.

```
<EditText
    android:id="@+id/etPrvniOZOP"
    android:inputType="none"
```
Kalendář nastavíme v souboru .kt, kde vytvoříme funkci setupDatePicker, kterou na pole EditText namapujeme pomocí jeho id (`etPrvniOZOP`). Využijeme importované třídy DatePickerDialog.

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

Na závěr máme v souboru fragment_add_elevator.xml Button (id `btnSaveElevator`), na který budeme mapovat akci uložení údajů o výtahu. V souboru .kt je to provedeno následovně:
```
binding.btnSaveElevator.setOnClickListener {
            addElevatorToFirestore()
}
```

Data jsou nejprve validována - získána z formuláře a převedena na správný formát.

```
private fun addElevatorToFirestore() {
        val nazev = binding.etNazev.text.toString()
        val ulice = binding.etUlice.text.toString()
        val cisloPopisne = binding.etCisloPopisne.text.toString()
        val mesto = binding.etMesto.text.toString()
        val druh = binding.spinnerDruh.selectedItem.toString()
        val nosnost = binding.etNosnost.text.toString().toIntOrNull()
        val patra = binding.etPatra.text.toString().toIntOrNull()
        val prvniOZOP = binding.etPrvniOZOP.text.toString()
```
Zkontrolujeme, zda jsou všechny údaje vyplněné. Pokud ne, upozorníme na to uživatele varovací hláškou pomocí Toast a ve zpracování dat nepokračujeme.
```
if (nazev.isEmpty() || ulice.isEmpty() || cisloPopisne.isEmpty() || mesto.isEmpty() ||
            nosnost == null || patra == null || prvniOZOP.isEmpty()) {
            Toast.makeText(requireContext(), "Vyplňte prosím všechny údaje.", Toast.LENGTH_SHORT).show()
            return
        }
```
Datumy jsou ve Firestore databázi ukládány jako datový typ timestamp. Proměnná `prvniOZOP` je však z formuláře získána jako String. Převedeme ji tedy na Timestamp.

```
 val simpleDateFormat = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault())
        val date = simpleDateFormat.parse(prvniOZOP)
        val timestamp = Timestamp(date)
```

Hodnotu `prvniOZOP` máme nyní uloženou v proměnné `timestamp` ve formátu Timestamp. S tímto formátem lze jednoduše pracovat co se přičítání a odečítání času týče. Vytvoříme si funkci pro přidání určitého počtu měsíců a roků k danému datu.

```
fun Timestamp.addYears(years: Int): Timestamp {
            val calendar = Calendar.getInstance().apply { time = this@addYears.toDate() }
            calendar.add(Calendar.YEAR, years)
            return Timestamp(calendar.time)
        }

        fun Timestamp.addMonths(months: Int): Timestamp {
            val calendar = Calendar.getInstance().apply { time = this@addMonths.toDate() }
            calendar.add(Calendar.MONTH, months)
            return Timestamp(calendar.time)
        }
```
Funkce využijeme k výpočtu dvou nových proměnných (`plannedOZ` a `plannedOP`), které se také propíšou do databáze, spolu s údaji explicitně zadanými uživatelem. Výpočet závisí na druhu výtahu, proto použijeme výraz `when`.
```
val (plannedOP, plannedOZ) = when (druh) {
            "Osobní" -> timestamp.addMonths(3) to timestamp.addYears(1)
            "Jídelní" -> timestamp.addMonths(6) to timestamp.addYears(3)
            else -> timestamp to timestamp // Neznámý typ výtahu
        }
````
Druhou kontrolou, kterou provedeme (mimo kontroly vyplnění všech polí), je porovnání hodnoty `nazev` s existujícími záznamy v databázi. Toto pole bude použito pro propojení kolekce `vytahy` s kolekcí `prohlidky`, proto je potřeba, aby byla každá položka unikátní. Pokud název není unikátním záznamem, pomocí Toast zobrazíme varovnou hlášku a data neuložíme.
```
{ snapshot ->
if (!snapshot.isEmpty) {
         Toast.makeText(
             requireContext(),
             "Výtah s tímto názvem již existuje. Vyberte prosím jiný název.",
             Toast.LENGTH_LONG
         ).show()
```
Pokud je vše v pořádku a data jsou připravená, vytvořime objekt `vytah` jako hashMapOf, tedy mapu klíčů (polí pro následné uložení do databáze) a jejich hodnot.
```
 val vytah = hashMapOf(
                        "nazev" to nazev,
                        "ulice" to ulice,
                        "cisloPopisne" to cisloPopisne,
                        ....)
```
Celý objekt `vytah` s nastavenými hodnotami uložíme do Firestore pomocí .add. Pokud je akce úspěšná, informujeme uživatele pomocí Toast a vrátíme ho na HomeFragment.
```
vytahyRef
             .add(vytah)
             .addOnSuccessListener { documentReference ->
                     Toast.makeText(
                         requireContext(),
                         "Výtah byl úspěšně přidán!",
                         Toast.LENGTH_SHORT
                     ).show()
                            findNavController().navigate(R.id.homeFragment)
                        }
```
# AddInspectionFragment

Druhý Fragment využívá stejných funkcionalit jako AddElevatorFragment.

Logika je rozšířena o Spinner načítající seznam výtahů z kolekce `vytahy`. Inicializujeme ho jako prázdný seznam pomocí mutableListOf.
`private var elevatorNames = mutableListOf<String>()`
Vytvoříme si funkci pro získání seznamu výtahů z kolekce `vytahy`, konkrétně polí `nazev`, a jejich načtení do `elevatorNames`.
```
private fun fetchElevators() {
        vytahyRef.get()
            .addOnSuccessListener { result ->
                elevatorNames.clear()
                for (document in result) {
                    val elevatorName = document.getString("nazev") ?: "Neznámý"
                    elevatorNames.add(elevatorName)
                }
                setupElevatorSpinner()
            }
            .addOnFailureListener { e ->
                Toast.makeText(requireContext(), "Chyba při načítání výtahů: ${e.message}", Toast.LENGTH_SHORT).show()
            }
    }
```
Seznam výtahů vložíme do `spinnerVytah` pomocí ArrayAdapter.
```
private fun setupElevatorSpinner() {
        val adapter = ArrayAdapter(
            requireContext(),
            android.R.layout.simple_spinner_item,
            elevatorNames
        ) adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        binding.spinnerVytah.adapter = adapter
    }
```
AddInspectionFragment nejen přijímá data z kolekce `vytahy`, ale také vkládá, respektive upravuje data existující. Proběhlá OZ nebo OP (tedy úspěšné uložení záznamu do kolekce `prohlidky`) znamená, že proměnná `plannedOZ` nebo `plannedOP` v kolekci `vytahy` se musí také upravit, neboť předtím naplánovaná OP nebo OZ již proběhla a je nutné naplánovat novou.
Nový datum plánové OP je počítaný od původního `plannedOP` záznamu v kolekci `vytahy`, zatímco nový datum plánované OZ je počítaný od datumu provedení aktuální OZ (tedy od hodnoty, kterou uživatel zrovna zadal, kterou máme pro účely výpočtů uloženou v proměnné `calendar`). Počet přidaných měsíců nebo roků se liší dle druhu výtahu. Tento údaj musíme také získat z kolekce `vytahy`.

Nejprve tedy získáme potřebné údaje z kolekce `vytahy`. Údaje chceme získat o výtahu, ke kterému se uživatel snaží přidat proběhlou OZ nebo OP, tedy o tom, který uživatel vybral ve výše definovaném Spinneru. Hledáme tedy právě jeden záznam, kde pole `nazev` v kolekci `vytahy` odpovida aktuální proměnné `vytah` (která se následně propíše do kolekce `prohlidky`).
```
val elevatorRef = vytahyRef.whereEqualTo("nazev", vytah).limit(1)
        elevatorRef.get()
            .addOnSuccessListener { documents ->
                if (documents.isEmpty) {
                    Toast.makeText(requireContext(), "Výtah nebyl nalezen.", Toast.LENGTH_SHORT)
                        .show()
                    return@addOnSuccessListener
                }

val elevator = documents.first()
val plannedOZ = elevator.getTimestamp("plannedOZ") ?: Timestamp.now()
val plannedOP = elevator.getTimestamp("plannedOP") ?: Timestamp.now()
val vytahTyp = elevator.get("druh")
```
Nyní můžeme provést výpočet.
```
if (prohlidkaTyp == "OZ") {
                    calendar.time = timestamp.toDate()
                    if (vytahTyp == "Osobní") {
                        calendar.add(Calendar.YEAR, 1)
                    } else { // Jídelní výtah
                        calendar.add(Calendar.YEAR, 3)
                    }
                    newPlannedOZ = Timestamp(calendar.time)
                    newPlannedOP = plannedOP

                } else { // OP
                    vcas = timestamp.toDate().compareTo(plannedOP.toDate()) <= 0

                    calendar.time = plannedOP.toDate()

                    if (vytahTyp == "Osobní") {
                        calendar.add(Calendar.MONTH, 3)
                    } else { // Jídelní výtah
                        calendar.add(Calendar.MONTH, 6)
                    }
                    newPlannedOP = Timestamp(calendar.time)
                    newPlannedOZ = plannedOZ
                }
```
Po úspěšném přidání nové proběhlé OZ nebo OP do kolekce `prohlidky` můžeme aktualizovat i data daného výtahu v kolekci `vytahy`.
```
val elevatorUpdates: MutableMap<String, Any> = hashMapOf(
                            "plannedOZ" to newPlannedOZ,
                            "plannedOP" to newPlannedOP
                        )
elevator.reference.update(elevatorUpdates)
```
# CalendarFragment

Pro tento fragment byla využita knihovna MaterialCalendarView, která usnadňuje implementaci kalendáře a umožňuje potřebnou funkcionalitu:
* Umožňuje rozklikávat jednotlivé dny a zobrazit vztahující se události.
```
AlertDialog.Builder(requireContext())
            .setTitle("Záznamy pro ${formattedDate}")
            .setMessage(message)
            .setPositiveButton("OK", null)
            .show()
    }
```
* Event Decorators: Poskytuje možnost zvýraznit konkrétní dny pomocí dekorátorů (barev) pro vizualizaci událostí:
```
class EventDecorator(
        private val color: Int,
        private val dates: Set<CalendarDay>
    ) : DayViewDecorator {
        override fun shouldDecorate(day: CalendarDay): Boolean {
            return dates.contains(day)
        }

override fun decorate(view: DayViewFacade) {
            view.addSpan(DotSpan(8f, color))
        }
    }
```

* Umožňuje přizpůsobení vzhledu:

```
<com.prolificinteractive.materialcalendarview.MaterialCalendarView
        app:mcv_selectionColor="@color/background"
        app:mcv_weekDayTextAppearance="@style/CalendarCustomStyle"
        app:mcv_headerTextAppearance="@style/CalendarCustomStyle"
        app:mcv_dateTextAppearance="@style/CalendarCustomStyle"
        app:mcv_arrowColor="@color/white"
        ...
```
* Podpora přechodu mezi měsíci - jednoduchá navigace.

