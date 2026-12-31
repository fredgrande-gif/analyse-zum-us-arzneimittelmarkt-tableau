# US-Arzneimittelmarkt – Eine gesundheitsökonomische Analyse

**Business-Intelligence-Datenprojekt mit Tableau (CRISP-DM)**  
*Allokation versus Krankheitslast und Innovation: Adressieren die US-Arzneimittelausgaben und die jährlichen Zulassungen neuer Arzneimittel die tatsächliche Krankheitslast der Bevölkerung?*

---

## Projektüberblick

Die Arzneimittelausgaben in den USA steigen kontinuierlich – allein im untersuchten Medicare-Segment summieren sie sich im Zeitraum **2020–2024 auf rund 786 Mrd. USD** bei knapp **1,50 Mrd. Patientenjahren/-fällen** (**525,28 USD** durchschnittliche Ausgaben pro Patient). Aus gesundheitsökonomischer Perspektive stellt sich dabei die zentrale Frage, ob diese finanziellen Ressourcen sowie die Innovationsaktivität der Pharmaindustrie dort ankommen, wo die Bevölkerung die höchste Krankheitslast trägt.

Dieses Portfolioprojekt verknüpft drei öffentliche Primärdatenquellen (Medicare-Ausgaben, epidemiologische Krankheitslast in DALYs und FDA-Neuzulassungen) über eine harmonisierte Therapiegebiets-Taxonomie in **Tableau** und untersucht den Markt entlang des **CRISP-DM-Prozesses** (*Cross-Industry Standard Process for Data Mining*).

### Enthaltene Projektartefakte

| Datei | Beschreibung |
| :--- | :--- |
| **[`Tableau-Datenprojekt.twbx`](./Tableau-Datenprojekt.twbx)** | Paketiertes Tableau Workbook (inkl. aller aufbereiteten Datenextrakte und interaktiver Story) |
| **[`Screencast.mp4`](./Screencast.mp4)** | Kommentierter Video-Walkthrough (ca. 15,5 Min.) durch Methodik, Datenmodell und alle Dashboards |
| **[`assets/`](./assets/)** | Hochauflösende Vorschau-Screenshots aller Story-Ansichten |

> **Hinweis zur Nutzung:**  
> - Das paketierte Workbook (`.twbx`) enthält bereits alle benötigten Daten und kann direkt mit **Tableau Desktop** oder dem kostenlosen **[Tableau Reader](https://www.tableau.com/products/reader)** geöffnet werden.  
> - Den **[Screencast (`Screencast.mp4`)](./Screencast.mp4)** können Sie über die Dateiansicht auf GitHub per *„View raw“ / „Download raw file“* herunterladen und lokal abspielen.

---

## Zentrale Forschungsfragen & Kernergebnisse

1. **Marktkonzentration & Kostentreiber:** *Wie verteilen sich die Medicare-Arzneimittelausgaben auf Therapiegebiete und einzelne Präparate?*  
   - Die Ausgaben sind stark konzentriert: Wenige umsatzstarke Blockbuster – angeführt von Antikoagulanzien (*Eliquis*, *Xarelto*), Antidiabetika/GLP-1- bzw. SGLT2-Präparaten (*Trulicity*, *Jardiance*, *Ozempic*, *Januvia*, *Farxiga*) sowie Onkologika/Immunologika (*Revlimid*, *Humira*) – treiben einen erheblichen Teil der Gesamtkosten.

2. **Allokation vs. Krankheitslast:** *Stehen die Ausgaben in einem angemessenen Verhältnis zur realen Krankheitslast (gemessen in DALYs)?*  
   - Es zeigen sich deutliche Allokationsdiskrepanzen: **Stoffwechsel / Diabetes** verursacht die höchsten Gesamtausgaben bei vergleichsweise moderater DALY-Gesamtlast und weist damit die mit Abstand höchsten Kosten je 1 Mio. DALYs auf.  
   - Umgekehrt weisen **Psychiatrie** und **Neurologie** trotz sehr hoher gesellschaftlicher Krankheitslast vergleichsweise niedrige Arzneimittelausgaben im betrachteten Segment auf.  
   - Im Zeitverlauf (2020–2023) steigen die Ausgaben deutlich dynamischer an, während die Krankheitslast (DALYs) weitgehend stagniert bzw. leicht rückläufig ist.

3. **Innovationsdynamik:** *Spiegeln die FDA-Neuzulassungen (2000–2025) die Krankheitslast der Bevölkerung wider?*  
   - Die Innovationspipeline wird klar von der **Onkologie (inkl. Hämatologie)** mit **432 Neuzulassungen** dominiert, gefolgt von **Infektiologie (337)** und **Stoffwechsel / Diabetes (223)**.  
   - Chronische Volkskrankheiten mit hoher DALY-Last – insbesondere im Bereich psychischer und neurologischer Erkrankungen – sind in der Zulassungsstatistik im Verhältnis zu ihrer Krankheitslast geringer repräsentiert, was auf kommerzielle und regulatorische Anreizstrukturen (z. B. *Orphan Drug Act*, *Accelerated Approval*, Preissetzungsmacht in Spezialindikationen) hindeutet.

---

## Einblick in die Tableau-Story

### 1. Intro – Fragestellung, Zielsetzung & Methodik
![Story Point 1 – Intro](./assets/01_intro.png)

### 2. Ausgaben vs. Krankheitslast – KPIs, Allokationsmatrix & Top-10-Arzneimittel
*Interaktives Dashboard mit Cross-Filtering nach Therapiegebiet und Jahr (2020–2024): Gegenüberstellung von Medicare-Gesamtausgaben und DALYs (Blasengröße = Patientenanzahl) sowie Ranking der Top-10-Arzneimittel.*

![Story Point 2 – Ausgaben vs. Krankheitslast](./assets/02_ausgaben_vs_krankheitslast.png)

### 3. Kosteneffizienz je Therapiegebiet – Zeitverlauf & Kosten je 1 Mio. DALYs
*Entkopplung von Ausgabenwachstum und Krankheitslast im Zeitverlauf (2020–2023) sowie Vergleich der spezifischen Ausgabenintensität (Kosten je 1 Mio. DALYs) über alle Therapiegebiete.*

![Story Point 3 – Kosteneffizienz je Therapiegebiet](./assets/03_kosteneffizienz_therapiegebiet.png)

### 4. FDA-Zulassungen – Innovationsaktivität im Zeitverlauf (2000–2025)
*Langfristige Entwicklung der FDA-Neuzulassungen (NDA/BLA) als gestapeltes Flächendiagramm und Verteilung des Innovationsvolumens nach Therapiegebieten als Treemap.*

![Story Point 4 – FDA-Zulassungen](./assets/04_fda_zulassungen.png)

---

## Datengrundlage & Methodik (CRISP-DM)

### Datenquellen
| Bereich | Quelle | Zeitraum & Kennzahlen |
| :--- | :--- | :--- |
| **Arzneimittelausgaben** | **CMS** (*Centers for Medicare & Medicaid Services* – Medicare Part D Spending by Drug) | **2020–2024** · Gesamtausgaben, Patientenanzahl, Ausgaben pro Patient auf Wirkstoff-/Präparateebene |
| **Krankheitslast** | **IHME** (*Global Burden of Disease Study* – GBD) | **2010–2023** (Fokus 2020–2023) · *Disability-Adjusted Life Years* (DALYs) für die USA nach Krankheitsursachen |
| **Innovation / Pipeline** | **FDA** (*Drugs@FDA* – New Drug Applications / Biologics License Applications) | **2000–2025** · Jährliche Medikamenten-Neuzulassungen nach Wirkstoff, Sponsor, Zulassungstyp und Review-Priorität |

### Data Preparation & Datenmodellierung
Da die drei Primärquellen im Rohzustand über keinen gemeinsamen Schlüssel verfügen, umfasste die Datenaufbereitung folgende Kernschritte:
1. **Taxonomie-Harmonisierung:** Algorithmische Zuordnung tausender Medikamentenwirkstoffe (CMS & FDA) sowie Überführung der epidemiologischen GBD-Krankheitsursachen in eine einheitliche Taxonomie **primärer Therapiegebiete** inklusive manueller Qualitätssicherung.
2. **Bereinigung & Transformation:** Zusammenführung und Korrektur fehlerhaft kodierter FDA-Rohdateien sowie Transformation der Medicare-Ausgabendaten vom *Wide*- ins *Long*-Format für zeitreihenübergreifende Analysen in Tableau.
3. **Relationales Datenmodell (Tableau Relationships):** Verknüpfung der drei Faktenebenen über die Dimension der Therapiegebiete auf logischer Beziehungsebene (*Noodles*), sodass unterschiedliche Granularitäten ohne Duplikationsartefakte gemeinsam ausgewertet werden können.
4. **Visuelles Prototyping & Design:** Vorab-Konzeption des Dashboard-Layouts per HTML-Mockup und Umsetzung in Tableau mit konsistenter Farbkodierung je Therapiegebiet, kontextsensitiven Tooltips und Story-Navigation.

---

## Projekt lokal öffnen

1. Repository klonen oder `Tableau-Datenprojekt.twbx` direkt herunterladen:
   ```bash
   git clone https://github.com/fredgrande-gif/analyse-zum-us-arzneimittelmarkt-tableau.git
   ```
2. `Tableau-Datenprojekt.twbx` in **Tableau Desktop** (oder **Tableau Reader**) öffnen.
3. Zum Einstieg den Tab **`US-Arzneimittelmarkt - Eine gesundheitsökonomische Analyse`** (Tableau Story) im Präsentationsmodus (`F7`) starten oder parallel `Screencast.mp4` ansehen.

---

## Autor

**Frederic Grande**  
*Business Intelligence Portfolio-Projekt*
