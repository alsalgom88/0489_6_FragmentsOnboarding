# 📱 Activitat 6 — Fragments i Onboarding amb Navigation

**Mòdul 0489 – Programació multimèdia i aplicacions mòbils**

## 🎯 Objectiu de l’activitat

Aprendre a construir una aplicació Android modular utilitzant **Fragments** i a gestionar la **navegació entre pantalles** mitjançant el **Navigation Component** i el **navGraph**, implementant un flux d’**onboarding**.

---

## 🧠 PART 1 — TEORIA

### 1️⃣ Què és un Fragment?

Un **Fragment** és una part reutilitzable de la interfície d’usuari dins d’una **Activity**.

* Representa una pantalla o part d’una pantalla
* Té el seu propi **cicle de vida**
* Sempre ha d’estar **contingut dins d’una Activity**

📌 Avantatges:

* Interfícies modulars
* Reutilització de pantalles
* Millor organització del codi

---

### 2️⃣ Activity contenidora

En aquest projecte, **MainActivity** actua com a contenidor dels fragments.

👉 L’Activity **no pinta la UI directament**, sinó que conté un:

```xml
NavHostFragment
```

Aquest element és el **contenidor real** on Android canvia els fragments.

---

### 3️⃣ Navigation Component

El **Navigation Component** és la manera recomanada per Android per gestionar navegació.

Permet:

* Definir les pantalles
* Definir els camins entre pantalles
* Gestionar el botó enrere automàticament
* Centralitzar la navegació

---

### 4️⃣ navGraph (nav_graph.xml)

El **navGraph** és un fitxer XML que defineix:

* Tots els fragments de l’app
* El fragment inicial
* Les accions de navegació

Exemple conceptual:

```xml
<fragment android:id="@+id/onboarding1Fragment">
    <action android:id="@+id/action_to_onboarding2" />
</fragment>
```

📌 És el **mapa de navegació** de l’aplicació.

---

## 🧩 PART 2 — ESTRUCTURA DEL PROJECTE

## 📂 Estructura del projecte

El projecte segueix l’estructura estàndard d’una aplicació Android creada amb **Android Studio**, organitzada per facilitar la separació entre lògica, interfície i navegació.

```
app/
├── manifests/
│   └── AndroidManifest.xml
│
├── kotlin-java/
│   └── com.example.fragmentsonboarding/
│       ├── MainActivity.kt
│       ├── Onboarding1Fragment.kt
│       ├── Onboarding2Fragment.kt
│       ├── Onboarding3Fragment.kt
│       ├── HomeFragment.kt
│       └── BlankFragment.kt
│
├── res/
│   ├── anim/
│   │   ├── slide_in_left.xml
│   │   ├── slide_in_right.xml
│   │   ├── slide_out_left.xml
│   │   └── slide_out_right.xml
│   │
│   ├── layout/
│   │   ├── activity_main.xml
│   │   ├── fragment_onboarding1.xml
│   │   ├── fragment_onboarding2.xml
│   │   ├── fragment_onboarding3.xml
│   │   └── fragment_home.xml
│   │
│   ├── navigation/
│   │   └── nav_graph.xml
│   │
│   ├── drawable/
│   │   ├── onboarding1.xml
│   │   ├── onboarding2.xml
│   │   └── onboarding3.xml
│   │
│   ├── values/
│   │   ├── colors.xml
│   │   ├── strings.xml
│   │   └── themes.xml
│   │
│   └── xml/
│       ├── backup_rules.xml
│       └── data_extraction_rules.xml
│
└── Gradle Scripts/
```

---

## 🧩 Explicació dels elements principals

### 🔹 `MainActivity.kt`

Activity contenidora de l’aplicació.
Conté el **NavHostFragment**, que actua com a contenidor dinàmic dels fragments.

---

### 🔹 Fragments (`Onboarding*Fragment`, `HomeFragment`)

Cada fragment representa **una pantalla**:

* Pantalles d’onboarding
* Pantalla final (Home)

La navegació entre fragments **no es fa amb Intents**, sinó amb el **NavController**.

---

### 🔹 `nav_graph.xml`

Fitxer clau del projecte.
Defineix:

* El fragment inicial
* Tots els fragments
* Les accions de navegació entre ells

És el **mapa de navegació** de l’aplicació.

---

### 🔹 `res/anim`

Animacions utilitzades en els canvis de fragment per millorar l’experiència d’usuari.

---

### 🔹 `res/layout`

Disseny visual de cada pantalla (XML).
Cada fragment té el seu layout associat.

---

### 🔹 `res/drawable`

Recursos gràfics utilitzats a les pantalles d’onboarding.

---

## 📌 Idea clau

📍 **L’Activity conté → el NavHost → que mostra Fragments → governats pel navGraph**

---


### 📂 Fragments

* `Onboarding1Fragment`
* `Onboarding2Fragment`
* `Onboarding3Fragment`
* `HomeFragment`

### 📂 Recursos

* `res/layout` → interfícies dels fragments
* `res/navigation/nav_graph.xml` → flux de navegació
* `res/anim` → animacions entre fragments

---

## 🛠️ PART 3 — IMPLEMENTACIÓ

### 1️⃣ Configurar el NavHost

A `activity_main.xml` ha d’existir un `NavHostFragment` amb:

* `navGraph`
* `defaultNavHost=true`

---

### 2️⃣ Navegació entre fragments

Cada fragment utilitza el `NavController`:

```kotlin
findNavController().navigate(R.id.action_to_next)
```

La navegació **NO es fa amb intents**, sinó amb el **navGraph**.

---

### 3️⃣ Flux d’onboarding

L’ordre correcte és:

```
Onboarding1 → Onboarding2 → Onboarding3 → Home
```

Cada pantalla ha de:

* Mostrar informació
* Tenir botó “Següent” o “Començar”
* Navegar correctament

---

## 🧪 PART 4 — PRÀCTICA OBLIGATÒRIA

Has de:

1. Crear almenys **3 fragments d’onboarding**
2. Definir totes les transicions al `nav_graph.xml`
3. Utilitzar **Navigation Component**
4. Arribar a una pantalla **Home final**
5. Aplicar animacions entre fragments

📌 **No es permet** usar `Intent` per navegar entre fragments.

---

## ⭐ PART 5 — PRÀCTICA EXTRA 


### 🔹 Opció A — Onboarding només la primera vegada

* Utilitza `SharedPreferences`
* Si l’usuari ja ha vist l’onboarding, entra directament a Home

### 🔹 Opció B — Indicador de pàgines

* Mostra punts (●○○) segons la pantalla
* Canvia visualment en cada fragment

### 🔹 Opció C — Botó “Saltar”

* Permet saltar l’onboarding i anar directament a Home

### 🔹 Opció D — Animacions avançades

* Personalitza entrades i sortides dels fragments

---

## ✅ Avaluació

Es valorarà:

* Ús correcte de Fragments
* Navegació amb navGraph
* Estructura del projecte
* Funcionament del flux
* Codi net i comentat
* Implementació del punt extra (si n’hi ha)

---

🧠 *“Fragments are small… until you understand them.”* 😄
Benvingut/da al món real d’Android.
