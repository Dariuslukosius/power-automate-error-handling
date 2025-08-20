# Power Automate Error Handling Flow

Šis repository demonstruoja **Cloud Flow** su **Scope** ir **Error Handling**, kurį naudoju kasdieniame darbe. Tai puikus pavyzdys, ką galiu parodyti darbo pokalbyje apie procesų valdymą ir exception handling.

---

## 1. Flow struktūra

**Trigger:** `When a new response is submitted`

### **Scope 1: When a new response is submitted**
Veiksmai:
- **Get response details** – gaunama naujo atsakymo informacija iš Forms.
- **HTTP** – siunčiama užklausa į kitą servisą (pvz., duomenų sinchronizavimui).
- **Send an email (V2)** – pranešimas atsakingam asmeniui apie naują atsakymą.

### **Scope 2: Handle Errors**
Veiksmai:
- **Compose** – pasiruošiamas error pranešimas.
- **Compose Flow Run URL** – sugeneruojamas nuorodos į konkretaus flow run puslapį URL.
- **Post message in a chat or channel (Teams)** – siunčiamas pranešimas į Teams kanalą su nuoroda, kad galima būtų greitai patikrinti ir spręsti problemą.

---

## 2. Screenshots

### 2.1 Visas Flow
![Flow Overview](flow_overview.png)

**Komentaras:** matosi trigeris, pagrindinis Scope ir error handling Scope.

---

### 2.2 Handle Errors Scope – Run After nustatymai
![Handle Errors Run After](handle_errors_run_after.png)

**Komentaras:**  
- `Configure Run After` leidžia Handle Errors Scope veikti tik kai pagrindinis Scope nepavyksta.  
- Tai pagrindinis principas tvarkant exception: **nepertraukiame viso flow, o signalizuojame apie klaidą**.  
- Šis metodas leidžia lengvai stebėti ir loguoti klaidas bei greitai reaguoti.

---

## 3. Error Handling logika (pokalbiui)

Kai flow veikia, aš visada:

1. Nustatau **Scope** su veiksmų grupe.
2. Sukuriu antrą **Handle Errors Scope** su `Run After` parametrais:
   - Jei pagrindinis Scope nepavyko (`has failed`, `has timed out`).
3. Surenku reikalingą info (`Compose`, `Flow Run URL`) ir siunčiu į Teams.
4. Tokiu būdu flow nepertraukiamas, klaidos loguojamos ir lengvai matomos.

**Nauda:**  
- Aiškus klaidų atsekamumas.  
- Greita reakcija į problemą.  
- Užtikrinta, kad kiti flow veiksmai nebus sustabdyti.

---

## 4. Pastabos

- Naudoju **Scope + Run After**, nes tai labiau valdomas ir profesionalus būdas nei vien tik „Configure run after“ ant atskirų veiksmų.  
- Teams pranešimas su nuoroda į konkretaus run puslapį labai pagreitina troubleshooting.  
- Galima lengvai išplėsti, jei reikės papildomų alert’ų ar log’ų kitur (email, SharePoint, DB).

---

**Repo tikslas:** parodyti mano gebėjimą kurti **robustus Power Automate flow** su profesionaliu error handling, tinkamą prezentacijai darbo pokalbyje.

