# Praxis-Kalender · Hausarztpraxis Dr. med. Victoria Yar

Abwesenheiten und Urlaubskonto für die Hausarztpraxis Dr. med. Victoria Yar, Hamburg Barmbek: **Urlaub, Krank (AU), Kind krank,
Fortbildung, Abwesend** – plus Sonderurlaub, Überstundenabbau, Berufsschule,
Mutterschutz/Elternzeit und Praxisschließung.

Läuft auf einem normalen IONOS Webspace: **PHP 7.4+**, keine Fremddienste,
alle Daten bleiben auf dem eigenen Server.

---

## 1. Installation auf IONOS (ca. 10 Minuten)

1. **Dateien hochladen** – per FTP (z. B. FileZilla) oder über den IONOS File Manager
   den ganzen Ordner `praxis/` in den Webspace legen, z. B. nach
   `/kalender/`. Danach ist die Anwendung unter
   `https://ihre-domain.de/kalender/` erreichbar.

2. **Konfiguration anlegen** – `config.example.php` in `config.php` umbenennen.
   Für den Start genügt die Voreinstellung (`'driver' => 'sqlite'`) – es wird
   automatisch eine Datenbankdatei unter `data/praxis.sqlite` angelegt.

   *Mit MySQL* (empfohlen, wenn im IONOS-Control-Panel eine Datenbank vorhanden ist):
   ```php
   'driver' => 'mysql',
   'host'   => 'db1234567890.hosting-data.io',   // aus IONOS > Hosting > Datenbanken
   'name'   => 'dbs1234567',
   'user'   => 'dbu1234567',
   'pass'   => 'Ihr-Datenbank-Passwort',
   ```
   Die Tabellen legt die Anwendung beim ersten Aufruf selbst an.

3. **Schreibrechte** – der Ordner `data/` muss vom Webserver beschreibbar sein
   (Rechte 755 oder 775). Das gilt für die SQLite-Datenbank **und** für die
   hochgeladenen Nachweise unter `data/nachweise` (wird automatisch angelegt).

   Die mitgelieferte `.user.ini` erlaubt Uploads bis 12 MB. Falls IONOS kleinere
   Werte erzwingt, zeigt die Anwendung im Upload-Feld die tatsächliche Grenze an.

4. **SSL einschalten** – im IONOS-Control-Panel das kostenlose SSL-Zertifikat für die
   Domain aktivieren. Die mitgelieferte `.htaccess` leitet HTTP automatisch auf HTTPS um.

5. **Erste Einrichtung** – die Seite im Browser öffnen. Beim ersten Aufruf werden
   Praxisname, Bundesland (Hamburg ist voreingestellt) und das erste Benutzerkonto abgefragt.
   Passwort: mindestens 10 Zeichen.

6. **PHP-Version prüfen** – IONOS > Hosting > PHP-Einstellungen: PHP 8.1 oder neuer wählen.

---

## 2. Bedienung

### Für die Praxisleitung – fünf Reiter

| Reiter | Inhalt |
|---|---|
| **Kalender** | Oben der Heute-Streifen (wer ist da, wer fehlt) und offene Anträge. Darunter der Plan, umschaltbar zwischen **Woche**, **Monat** und **Jahr**. Auf ein Feld tippen legt einen Eintrag an. |
| **Urlaub** | Urlaubskonten aller: Anspruch, Übertrag, genommen, geplant, Rest – dazu Krank-, Kind-krank- und Fortbildungstage. |
| **Auswertung** | Abwesenheiten und Fehlzeiten: **bis heute**, ganzes Jahr, ein Monat oder ein **eigener Zeitraum**. Ganz oben steht je Person „abwesend gesamt", darunter die Aufschlüsselung. Mit CSV-Export. |
| **Team** | Personen anlegen und ändern; darunter die **Zugänge** zum Anmelden. |
| **Einstellungen** | Praxisname, Bundesland, eigenes Passwort, Excel-Export. |

Der grüne Knopf **+ Eintrag** unten rechts ist immer erreichbar.

### Reiter „Lohn" – Auswertung für die Steuerberatung

Fehlzeiten je Person für einen Monat, ein ganzes Jahr oder einen frei gewählten
Zeitraum – als **Excel-Datei**, als CSV für DATEV und als Druckansicht.

Die wichtigste Zahl steht oben rechts auf jeder Karte: **Fehlzeiten ohne Urlaub** –
die Tage, an denen jemand nicht zur Arbeit kam, ohne dass es Urlaub oder etwas
Dienstliches war. Daneben steht der Urlaub im Zeitraum. Darunter sind die Arten in
Gruppen getrennt:

| Gruppe | Arten |
|---|---|
| **Fehlzeiten ohne Urlaub** | Krank, Kind krank, Abwesend/Sonstiges, Sonderurlaub, unbezahlter Urlaub |
| Mutterschutz / Elternzeit | eigene Gruppe, damit lange Zeiten die Fehlzeiten nicht überdecken |
| Dienstlich / Ausgleich | Fortbildung, Berufsschule, Überstundenabbau |
| Urlaub | Urlaub |

Gruppen ohne Einträge werden weggelassen – außer den Fehlzeiten: Hat jemand keine,
steht dort ausdrücklich „keine". Die ausführliche Urlaubsrechnung steht im Reiter
**Urlaub**; die Auswertung zeigt den Resturlaub nur als eine Zeile. Krankheitsbezogene
Hinweise (Sechs-Wochen-Grenze, Kinderkrankentage) stehen in der Auswertung.

Enthalten ist genau das, was die Lohnabrechnung braucht:

* Urlaub, bezahlter Sonderurlaub, **unbezahlter Urlaub**
* Krankheitstage als Arbeits- **und** Kalendertage, dazu jeder Zeitraum einzeln –
  für die U1-Erstattung und die Sechs-Wochen-Frist der Entgeltfortzahlung
* Kind-krank-Tage, Mutterschutz und Elternzeit
* Fortbildung, Berufsschule, Überstundenabbau
* Urlaubsstand zum Jahresende für die Rückstellung

Automatische Hinweise: bei unbezahltem Urlaub ab fünf zusammenhängenden
Arbeitstagen (Unterbrechung im Lohnkonto, Meldung zur Sozialversicherung) und
beim Überschreiten von 42 Krankheits-Kalendertagen in zwölf Monaten.

### Was eine Mitarbeiterin selbst ändern darf

Trägt eine Mitarbeiterin etwas für sich ein – Urlaub, Sonderurlaub, unbezahlter
Urlaub, Abwesend, Fortbildung, Berufsschule, Überstundenabbau – ist das zunächst
ein **Antrag** und geht an die Praxisleitung. Solange er dort noch offen liegt,
kann sie ihn selbst ändern oder zurückziehen.

**Sobald die Praxisleitung entschieden hat, steht der Eintrag fest.** Er lässt
sich dann weder ändern noch löschen – das kann nur noch die Praxisleitung. Dasselbe
gilt für alles, was die Praxisleitung selbst eingetragen hat, und für eine
Krankmeldung, die vom Moment der Meldung an gilt. Öffnet eine Mitarbeiterin so
einen Eintrag, sieht sie ihn nur noch an, mit dem Hinweis, an wen sie sich wenden
muss. Einen **Nachweis** darf sie dagegen jederzeit nachreichen – der ändert am
Eintrag nichts.

Das ist nicht nur in der Oberfläche so: der Server weist jede Änderung und jede
Löschung ab, auch wenn sie an der Oberfläche vorbei geschickt wird.

### Bericht für eine einzelne Person

In der *Auswertung* neben dem Zeitraum die **Person** wählen – oder auf einer Karte
**Einzeln ansehen** tippen. Dann steht nur diese Person auf der Seite, oben ihre
Fehlzeiten und ihr Urlaub, darunter **jeder einzelne Eintrag** im Zeitraum mit
Arbeits- und Kalendertagen, Gruppe und Status. Reicht ein Eintrag über den Rand des
Zeitraums hinaus, zählt nur der Teil darin; das steht dann dabei.

Der Zeitraum ist frei: ein Monat, das ganze Jahr, „bis heute" oder unter
**Eigener Zeitraum** ein beliebiges Von–Bis – auch über den Jahreswechsel, etwa vom
01.09. bis zum 31.08. des Folgejahres.

Herunterladen lässt sich der Bericht als **Excel-Datei** (Blatt *Zusammenfassung*
und Blatt *Alle Einträge*) oder als CSV, Dateiname mit Name und Zeitraum, z. B.
`Abwesenheiten-Samira-Ahmadi-2026-10-01-bis-2026-10-31.xlsx`. **Drucken / als PDF**
druckt nur diese Person, mit Praxisname und Erstellungsdatum; auf dem iPad über
*Teilen → In Dateien sichern* als PDF ablegen. Notizen und Diagnosen stehen in
keinem Bericht. Berichte sehen nur die Praxisleitung und die Steuerberatung.

### Die Excel-Dateien

Alles, was man herunterladen kann, gibt es als fertig formatierte **.xlsx-Datei**:
feste Spaltenbreiten, fixierte Kopfzeile, Filterzeile, Datumsformat `TT.MM.JJJJ`,
Zahlen als Zahlen (nicht als Text) und ein roter Resturlaub, wenn mehr verplant ist
als vorhanden. Sie lässt sich ohne Nachbearbeitung öffnen, drucken und weitergeben.

| Datei | Blätter |
|---|---|
| *Einstellungen* → **Abwesenheiten als Excel-Datei** | **Übersicht** je Person · **Abwesenheiten** (jeder Eintrag einzeln, nach Person und Datum sortiert) · **Feiertage** des Jahres |
| *Auswertung* → **Excel-Datei** | **Fehlzeiten** je Person · **Einzelne Zeiträume** · **Erläuterung** der Spalten |

Daneben steht jeweils ein **CSV**-Knopf für Programme, die nur CSV lesen – etwa
beim Import in DATEV. Die Excel-Datei wird ohne Fremdbibliothek erzeugt; auf dem
Webspace muss nichts nachinstalliert werden.

Den Jahresexport mit allen Notizen bekommt nur die **Praxisleitung**. Die
Steuerberatung kann ausschließlich die Fehlzeiten-Datei ihres Zeitraums
herunterladen, Mitarbeiterinnen gar keine.

### Für Mitarbeiterinnen mit Zugang – zwei Reiter

| Reiter | Inhalt |
|---|---|
| **Kalender** | Der Plan des ganzen Teams, nur zum Ansehen. |
| **Mein Urlaub** | Eigenes Urlaubskonto, eigene Einträge, **Urlaub beantragen**, eigenes Passwort ändern. |

### Mehrere Zeiträume auf einmal

Ein Eintrag kann aus mehreren Abschnitten bestehen. Beispiel: eine Woche im
Oktober, fünf Tage im November, drei im Dezember. Im Eintragsdialog auf
**+ weiterer Zeitraum** tippen, so oft wie nötig. Die Vorschau zählt alle
Abschnitte zusammen und zeigt den Resturlaub danach; gespeichert wird je
Abschnitt ein Eintrag, damit sich jeder einzeln ändern oder löschen lässt.

Wird ein bestehender Eintrag geöffnet, ist nur sein eigener Zeitraum zu sehen –
weitere Abschnitte legt man über einen neuen Eintrag an.

### Krankenschein und Nachweise hochladen

Das Feld **Nachweis** erscheint nur bei Arten, die einen Beleg brauchen:
**Krank (AU)**, **Kind krank** und **Fortbildung**. Bei Urlaub, Überstunden oder
Berufsschule bleibt es ausgeblendet. Dort lassen sich PDF-Dateien und Fotos
anhängen – ein abfotografierter Krankenschein reicht:

* **Krankenschein / AU (selbst)** – bei „Krank (AU)"
* **Krankenschein / Attest (Kind)** – bei „Kind krank"
* **Fortbildungs-Zertifikat** – bei „Fortbildung"
* **Sonstiger Nachweis** – für alles andere

Die Art wird passend zur Abwesenheit vorgeschlagen und lässt sich ändern. Mehrere
Dateien pro Eintrag sind möglich (z. B. Erst- und Folgebescheinigung). Der Haken
„Nachweis liegt vor" setzt sich beim Hochladen von selbst.

**Wer lädt hoch?** Die Praxisleitung für jede Person – und jede Mitarbeiterin mit
Zugang für sich selbst: *Mein Urlaub → beim Eintrag auf „Nachweis hochladen"*. Das
geht auch bei Einträgen, die die Leitung angelegt hat (der übliche Fall: Krankmeldung
wird eingetragen, die AU kommt später).

Im Kalender zeigt eine kleine Ecke in der Tagesspalte, dass ein Nachweis hinterlegt
ist. Die Leitung sieht außerdem oben die Liste **„Nachweis fehlt noch"** – alle
vergangenen Krank-, Kind-krank- und Fortbildungstage ohne Beleg.

### Meldungen an die Steuerberatung per E-Mail

Wird einer der gewählten Einträge angelegt – ob selbst gemeldet oder von der
Leitung erfasst – geht **am selben Tag automatisch** eine Nachricht an die
Steuerberatung, mit der Praxisleitung in Kopie.

Welche Arten gemeldet werden, stellen Sie unter *Einstellungen* ein:

| Art | Vorgabe | warum sie für die Lohnabrechnung zählt |
|---|---|---|
| Krank (AU) | an | Entgeltfortzahlung, Sechs-Wochen-Frist, U1-Erstattung |
| Kind krank | an | unbezahlt durch die Praxis, Kinderkrankengeld der Kasse |
| Mutterschutz / Elternzeit | an | Mutterschaftsgeld, U2-Umlage, Meldungen zur Sozialversicherung |
| Unbezahlter Urlaub | aus | ab fünf Arbeitstagen Unterbrechung im Lohnkonto |

Urlaub, Fortbildung, Berufsschule und Überstunden werden **nie** gemeldet.

Die Nachricht enthält Name, Art, Zeitraum, Arbeits- und Kalendertage, das
Meldedatum und – bei Krankheit – ob ein Nachweis in der Praxis vorliegt.
**Ohne Nachweis im Anhang und ohne Diagnose.**

Trägt eine Mitarbeiterin selbst etwas ein, gilt: eine **Krankmeldung** geht
sofort raus, ein **Antrag** (z. B. Elternzeit) erst, wenn die Praxisleitung ihn
genehmigt hat. Jeder Eintrag zeigt beim Öffnen, ob und wann er gemeldet wurde,
mit einem Knopf zum erneuten Senden.

Einrichtung unter *Einstellungen → Krankmeldung per E-Mail*:

| Feld | Wert bei IONOS |
|---|---|
| Postausgangsserver | `smtp.ionos.de` |
| Port | 587 (STARTTLS) oder 465 (SSL) |
| Postfach / Benutzername | die volle E-Mail-Adresse des Praxis-Postfachs |
| Passwort | Passwort dieses Postfachs |
| Absenderadresse | dasselbe Postfach – sonst weist IONOS die Nachricht ab |
| An | Adresse der Steuerberatung |
| Kopie an (Cc) | Adresse von Frau Dr. Yar |

Mit **Testnachricht senden** lässt sich das sofort prüfen. Klappt es nicht, sagt
**Verbindung prüfen** Schritt für Schritt, woran es liegt – vom fehlenden Feld bis
zum abgelehnten Passwort – und nennt den nächsten Schritt.

Sperrt der Hoster den direkten Versand, lässt sich unter **Versandweg** auf
*„Über PHP mail()"* umstellen; dann verschickt der Webserver die Nachricht selbst.

#### Wenn eine Meldung nicht rausgeht

Eine Meldung kann aus Gründen scheitern, für die der Kalender nichts kann: ein
falsches Postfach-Passwort, ein Mailserver, der gerade nicht erreichbar ist, eine
Empfängeradresse mit Tippfehler. Damit so etwas nicht unbemerkt liegen bleibt:

* Der **Grund steht am Eintrag** – im Klartext, zusammen mit dem Satz, was zu tun
  ist. Die Meldung geht nie verloren; der Eintrag selbst ist immer gespeichert.
* Im Reiter *Kalender* steht ganz oben die Karte **„Noch nicht an die
  Steuerberatung gemeldet"**, solange etwas offen ist. Die Zahl am Reiter
  *Kalender* zählt diese Meldungen mit.
* **Der Kalender versucht es von allein erneut** – aber nur bei Meldungen, deren
  Versand tatsächlich **gescheitert** ist, und nur in den ersten sieben Tagen danach.
  Sobald die Zugangsdaten stimmen, gehen diese Fehlschläge mit dem Speichern der
  Einstellungen raus. Ältere Fehlschläge schickt die Praxisleitung bewusst über
  **Jetzt senden** bzw. **Alle jetzt senden**.

#### Wann eine Meldung verschickt wird – und wann nie

Verschickt wird **genau einmal**, und zwar wenn

* ein neuer Eintrag einer gemeldeten Art angelegt wird (Krank, Kind krank, …), oder
* die Praxisleitung einen offenen Antrag genehmigt (z. B. Elternzeit).

**Nie** von allein verschickt werden:

* Einträge, die angelegt wurden, als der Versand noch nicht eingerichtet oder
  ausgeschaltet war – auch nicht, wenn er später eingeschaltet wird;
* Änderungen an einem bestehenden Eintrag (Zeitraum verlängert, Notiz ergänzt …);
* „Zur Kenntnis" bei einer Krankmeldung – die ging schon beim Eintragen raus;
* das Hochladen eines Krankenscheins oder Attests – der Nachweis ist nur für die
  Praxis und geht nie an die Steuerberatung;
* ein Eintrag, dessen Tage alle schon mit einer früheren Meldung derselben Art
  gemeldet wurden – auch wenn die Praxisleitung sie versehentlich doppelt einträgt.

Meldet sich eine Mitarbeiterin für einen Tag krank, für den sie schon krankgemeldet
ist – meist, weil sie den Krankenschein nachreichen will –, nimmt der Kalender das
nicht an. Stattdessen zeigt er direkt unter dem Datum einen Knopf zum vorhandenen
Eintrag, wo sie den Schein hochlädt. Ist sie länger krank, trägt sie nur die
**neuen** Tage ein; die gehen dann als eigene Meldung raus.

Wird eine Krankmeldung verlängert und soll die Steuerberatung den neuen Zeitraum
bekommen, im Eintrag auf **erneut senden** tippen.

**Der häufigste Fall: das Passwort des Postfachs wurde geändert.** Wird das
Mailpostfach bei IONOS mit einem neuen Passwort versehen, kennt der Kalender nur
noch das alte und der Mailserver lehnt ihn ab. Das Feld *Passwort des Postfachs*
ist dann rot umrandet und mit **„wird abgelehnt"** beschriftet. Neues Passwort
eintragen, **E-Mail-Einstellungen speichern** – mehr ist nicht nötig: alles
Liegengebliebene geht mit dem Speichern sofort raus.

Nachgeholt werden Meldungen aus den letzten 90 Tagen. Ein Antrag, der noch nicht
genehmigt ist, zählt nicht als offene Meldung – er wird erst mit der Genehmigung
verschickt.

**Wo landet das Passwort des Postfachs?**

* **Normalfall – einfach in der Anwendung eintragen.** Es wird in der Datenbank
  gespeichert, also in `data/praxis.sqlite`. Dieser Ordner ist per `.htaccess`
  gesperrt und über das Internet nicht erreichbar; an den Browser wird das
  Passwort nie zurückgegeben. **Für die Praxis ist das völlig in Ordnung – Sie
  müssen nichts weiter tun.**
* **Etwas strenger – in `config.php`.** Wer möchte, trägt die Zugangsdaten dort
  ein (Block `mail`); dann stehen sie nur in dieser einen Datei und nicht in der
  Datenbank. Nützlich vor allem, wenn die Datenbank öfter weitergegeben oder
  gesichert wird. Ist der Block vorhanden, hat er Vorrang, und die Felder in der
  Oberfläche werden ausgeblendet.

> Hinweis: E-Mail ist auf dem Transportweg verschlüsselt, aber nicht
> Ende-zu-Ende. Deshalb enthält die Nachricht bewusst nur das Nötigste und
> niemals eine Diagnose oder den Krankenschein.

### Updates einspielen

`api.php` und `index.html` gehören zusammen und tragen beide dasselbe Datum. Es
müssen **immer beide** hochgeladen werden. Passen sie nicht zusammen, steht oben
auf der Seite ein roter Hinweis mit beiden Ständen und einem Knopf, der die Seite
frisch vom Server holt. Die mitgelieferte `.htaccess` sorgt zusätzlich dafür, dass
der Browser die Oberfläche nicht zwischenspeichert – sonst zeigt Safari nach einem
Update unter Umständen noch tagelang die alte Seite.

## 3. Wer darf was

| | Praxisleitung | Mitarbeiterin | Steuerberatung | ohne Zugang |
|---|---|---|---|---|
| Plan ansehen | ✔ komplett | ✔ nur **Urlaub** der anderen | – | – |
| Für **jede** Person eintragen, ändern, löschen | ✔ | – | – | – |
| Für sich selbst Urlaub **beantragen** | ✔ (direkt gültig) | ✔ (Leitung genehmigt) | – | – |
| Sich selbst **krank melden** | ✔ | ✔ (gilt sofort, danach gesperrt) | – | – |
| Eigenen Antrag ändern/zurückziehen | ✔ | nur solange **offen** | – | – |
| Urlaubskonto | ✔ alle | ✔ nur das eigene | ✔ nur Jahreswerte | – |
| Nachweise hochladen | für alle | nur eigene | – | – |
| Nachweise ansehen | alle | nur eigene | nur wenn freigegeben | – |
| Fehlzeiten-Auswertung (Lohn) | ✔ | – | ✔ | – |
| Personen anlegen, Zugänge vergeben | ✔ | – | – | – |
| Praxis-Einstellungen | ✔ | – | – | – |

**Eine Person braucht keinen Zugang.** Die Leitung trägt Urlaub, Krankheit und alles
Weitere für sie ein – das ist der Normalfall für die meisten Praxen.

### Zugang jederzeit nachträglich anlegen

*Team → bei der Person auf **Zugang anlegen*** → Benutzername (wird vorgeschlagen),
Passwort vergeben, Rolle wählen, speichern. Das funktioniert auch Monate später:
alle bereits eingetragenen Tage gehören dann automatisch zum Konto dieser Person,
es geht nichts verloren.

* **Rolle „Leitung"** darf alles – sinnvoll für die Ärztin und die Praxismanagerin.
* **Rolle „Steuerberatung"** sieht ausschließlich den Reiter *Lohnabrechnung*: keinen
  Kalender, keine Notizen, keine Zugänge, keine Einstellungen, standardmäßig auch
  keine hochgeladenen Krankenscheine. Diese Person muss **nicht** im Team stehen –
  Zugang einfach unter *Team → Zugänge → + Zugang* anlegen und die Rolle wählen.
* **Rolle „Mitarbeiterin"**: sieht im Plan von den Kolleginnen **nur Urlaub** –
  genehmigten und auch **beantragten**, damit sich das Team abstimmen kann, bevor
  die Praxisleitung entscheidet. Beantragter Urlaub ist **gestrichelt** gezeichnet
  und in der Liste mit „beantragt" beschriftet; abgelehnte oder zurückgezogene
  Anträge sieht niemand außer der Leitung und der Antragstellerin. Krankheit,
  Kind krank, Fortbildung, Notizen und Nachweise der anderen bleiben verborgen.
  Die eigenen Daten sieht sie vollständig.
  * **Urlaub und ähnliche Wünsche** gehen als *Antrag* an die Leitung. Solange er
    offen ist, kann sie ihn ändern oder zurückziehen; **sobald er genehmigt ist,
    nicht mehr** – dann nur noch die Praxisleitung.
  * Eine **Krankmeldung** gilt sofort und ist danach für sie gesperrt: ändern
    oder löschen kann sie nur die Praxisleitung.
  * Umstellbar unter *Einstellungen → Was Mitarbeiterinnen von anderen sehen*.
  * **Mutterschutz / Elternzeit** steht Mitarbeiterinnen normalerweise **nicht**
    zur Auswahl – die Art taucht in ihrem Eintragsdialog gar nicht erst auf.
    Im Team-Dialog lässt sich das **je Person** freigeben (*darf Mutterschutz /
    Elternzeit selbst eintragen*); dann kann diese eine Mitarbeiterin es als
    Antrag stellen. Die Praxisleitung kann es ohnehin jederzeit für jede Person
    eintragen. Dass bei jemandem freigegeben ist, sehen die Kolleginnen nicht.
  * Von Kolleginnen sieht eine Mitarbeiterin außerdem **nicht** deren
    Urlaubsanspruch und keine Notizen.
* **Anmelden erlaubt** abschalten sperrt den Zugang, ohne etwas zu löschen (z. B. bei
  längerer Abwesenheit oder nach dem Austritt).
* Ein Zugang kann auch **ohne Person** bestehen (reines Verwaltungskonto).
* Die letzte Leitung lässt sich weder löschen noch herabstufen – so sperrt sich niemand aus.

Passwörter: mindestens 10 Zeichen. Beim Anlegen wird das Passwort im Klartext
angezeigt, damit Sie es weitergeben können – danach ist es nicht mehr lesbar.
Bitte die Mitarbeiterin bitten, es nach der ersten Anmeldung unter *Mein Urlaub*
selbst zu ändern.

### Wochenmuster und Teilzeit
Im Team-Dialog werden die Wochentage angetippt: **1× = ganzer Arbeitstag, 2× = halber
Tag, 3× = frei**. Daraus berechnet die Anwendung die Arbeitstage jeder Abwesenheit –
Wochenenden, Feiertage des gewählten Bundeslands und Tage vor dem Eintritt bzw. nach
dem Austritt zählen nicht mit.

Der Urlaubsanspruch wird in **Tagen** geführt. Faustregel bei Teilzeit:
`Vollzeittage × (Arbeitstage pro Woche ÷ 5)` – bei 28 Tagen Vollzeit und 3 Tagen
pro Woche also 16,8 ≈ 17 Tage.

### Wie gezählt wird

Gezählt werden **Kalendertage, nicht Einträge**. Jeder Tag zählt genau einmal –
auch wenn versehentlich zwei Einträge auf demselben Tag liegen. Überschneiden
sich zwei Arten am selben Tag, gilt diese Rangfolge:

`Krank` › `Kind krank` › `Mutterschutz` › `Unbezahlt` › `Sonderurlaub` ›
`Urlaub` › `Überstunden` › `Fortbildung` › `Berufsschule` › `Abwesend`

Daraus folgt unter anderem: Wer **im Urlaub krank** wird, trägt die Krankheit
über den Urlaubszeitraum ein – die betroffenen Tage wandern automatisch vom
Urlaubs- ins Krankheitskonto und der Urlaub steht wieder zur Verfügung
(§ 9 BUrlG).

Jede Zahl lässt sich nachprüfen: im Reiter *Urlaub* öffnet
**„… Urlaubseinträge anzeigen"** die Einzelposten hinter dem Konto.
Überschneidungen sind dort rot markiert, und im Kalender führt die Karte
**„Doppelte Einträge prüfen"** alle betroffenen Fälle auf. Beim Eintragen warnt
die Vorschau, wenn es für diese Person im gewählten Zeitraum schon etwas gibt.

### Was die Anwendung automatisch beachtet
* **Anteiliger Anspruch** bei Ein- oder Austritt im laufenden Jahr (1/12 je vollem Monat).
* **Übertrag ins Folgejahr** inklusive Feld „Hinweis erteilt am“. Seit den BAG-Urteilen
  vom 20.12.2022 verfällt Resturlaub nur, wenn die Mitarbeiterin nachweislich und
  individuell schriftlich auf den konkreten Resturlaub und die Verfallfrist hingewiesen
  wurde. Über „Hinweisschreiben erzeugen“ entsteht der fertige Text zum Ausdrucken.
* **6-Wochen-Grenze:** ab 42 Krankheits-Kalendertagen in rollierenden 12 Monaten
  erscheint ein Hinweis auf Entgeltfortzahlung (EFZG) und BEM.
* **Kinderkrankentage:** Hinweis ab 15 Tagen im Kalenderjahr
  (gesetzlicher Rahmen je Kind und Elternteil, Stand 2026).
* **Krank im Urlaub (§ 9 BUrlG):** Urlaubseintrag öffnen, Art auf „Krank (AU)“ stellen –
  die Tage gehen ins Urlaubskonto zurück.

---

### Bedienung unterwegs

* Der Dialog lässt sich **nach unten wischen**, um ihn zu schließen – oder über
  den Griff oben, den Knopf „Abbrechen", einen Tipp neben das Fenster, oder mit
  der Escape-Taste am Rechner.
* Optionale Datumsfelder (Eintritt, Austritt, Hinweisdatum) haben einen Knopf
  **Leeren**; im Eintrag setzt **Zurücksetzen** das ganze Formular auf Anfang.
* **Am Handy öffnet der Kalender in der Wochenansicht**: sieben Tage, große Felder,
  passt ohne seitliches Schieben auf den Bildschirm. **Nach links oder rechts
  wischen** blättert die Woche, „Zur aktuellen Woche" springt zurück. Darunter steht
  im Klartext, **wer an welchem Tag fehlt**. Die Woche um Neujahr zeigt beide Jahre
  richtig, mit Feiertagen.
* Am Handy steht der Kalender direkt unter dem Heute-Streifen; was zu erledigen ist
  (Anträge, Krankmeldungen …), fasst eine gelbe Zeile zusammen, die zu den Karten
  weiter unten springt.
* Monat und Jahr bleiben jederzeit wählbar. Am iPad – auch hochkant – passt der
  ganze Monat auf den Bildschirm; am Handy öffnet er mit dem heutigen Tag im Blick.
* Welche Ansicht Sie gewählt haben, merkt sich jedes Gerät für sich.
* **Vollbild** (Knopf über dem Kalender): der Plan füllt den ganzen Bildschirm, die
  Zeilen strecken sich auf die volle Höhe – wie ein Börsenchart. Am besten quer
  halten: am iPhone passt so der ganze Monat ohne Zoomen. Am Rechner, iPad und
  Android verschwinden auch Adress- und Tableiste. Woche, Monat und Jahr lassen sich
  im Vollbild umschalten und blättern; ein Tipp auf einen Tag öffnet den Eintrag
  darüber. Schließen über **✕ Schließen**, die Zurück-Geste oder Esc.
* Die **Jahresansicht** hat eigene Pfeile zum Vor- und Folgejahr; die Pfeile oben
  in der grünen Leiste sind größer zum Antippen.
* **Nachweise** (Krankenschein-Foto, PDF) öffnen innerhalb der Anwendung, mit einem
  großen **Zurück**-Knopf oben und **Speichern** daneben. Die Zurück-Geste am iPhone
  schließt die Ansicht ebenfalls – man landet wieder im Eintrag, nicht außerhalb.
* Über *Teilen → Zum Home-Bildschirm* legen Sie den Kalender wie eine App aufs
  iPad oder Handy; er öffnet dann ohne Browserleiste.

## 4. Datenschutz

Hier stehen Beschäftigtendaten und Krankheitszeiten – **besondere Kategorien nach
Art. 9 DSGVO**. Deshalb:

* **Keine Diagnosen** eintragen. „Krank“ genügt; das Notizfeld ist für Organisatorisches.
* Jede Person mit eigenem Konto – Zugänge nicht teilen.
* Mitarbeiterinnen sehen fremde Notizen nie. Ob sie im Plan auch die **Art** der
  Abwesenheit sehen (Urlaub, Krank …) oder nur, *dass* jemand fehlt, stellen Sie
  unter *Einstellungen* ein.
* Nur über **HTTPS** aufrufen; die `.htaccess` erzwingt das.
* `config.php` und der Ordner `data/` sind per `.htaccess` vom Webzugriff ausgenommen.
  Bitte nach der Installation einmal prüfen: `https://ihre-domain.de/kalender/config.php`
  darf **keinen** Inhalt anzeigen, und `…/data/praxis.sqlite` darf sich nicht herunterladen lassen.
* Einträge ausgeschiedener Mitarbeiterinnen nach Ablauf der Aufbewahrungsfristen löschen.

### Hochgeladene Nachweise

Krankenscheine und Atteste sind besonders schutzbedürftig. Deshalb:

* Die Dateien liegen in `data/nachweise` und sind über das Web **nicht direkt
  abrufbar** – weder über den Dateinamen noch durch Raten: jede Datei bekommt einen
  zufälligen Namen, und der Ordner ist per `.htaccess` gesperrt (zusätzlich ist dort
  die PHP-Ausführung abgeschaltet).
* Ausgeliefert wird nur über `api.php`, und nur nach Anmeldung und Rechteprüfung:
  **die Praxisleitung sieht alle, jede Mitarbeiterin ausschließlich ihre eigenen.**
* Erlaubt sind PDF, JPG, PNG, HEIC und WEBP. Der Typ wird am Inhalt geprüft, nicht am
  Dateinamen – eine als Bild getarnte PHP-Datei wird abgelehnt.
* Wird ein Eintrag oder eine Person gelöscht, verschwinden die zugehörigen Dateien mit.
* Für die Arbeitgeberkopie einer AU gibt es keine starre gesetzliche Aufbewahrungsfrist;
  sie ist zu löschen, sobald der Zweck entfällt. Unter *Einstellungen → Nachweise*
  löschen Sie mit einem Klick alles, was älter als 2, 3, 5 oder 10 Jahre ist. Welche
  Frist für Ihre Praxis passt, klären Sie bitte mit Steuerberatung bzw.
  Datenschutzbeauftragtem.
* Die AU selbst enthält keine Diagnose – bitte auch keine in die Notiz schreiben.
* Die **Steuerberatung** sieht die Nachweise nur, wenn die Praxisleitung das unter
  *Einstellungen* ausdrücklich freigibt. Für Lohnabrechnung und U1-Erstattung
  genügen in aller Regel die Zeiträume; der Krankenschein selbst gehört in die
  Personalakte der Praxis.
* In das Verzeichnis der Verarbeitungstätigkeiten aufnehmen (Zweck: Urlaubs- und
  Fehlzeitenverwaltung; Rechtsgrundlage: § 26 BDSG / Art. 6 Abs. 1 b DSGVO).

## 5. Sicherung

* **SQLite:** die Datei `data/praxis.sqlite` regelmäßig per FTP herunterladen –
  zusammen mit dem Ordner `data/nachweise`, sonst fehlen die Belege.
* **MySQL:** Export über phpMyAdmin im IONOS-Control-Panel.
* Zusätzlich im Reiter *Urlaubskonto* den **CSV-Export** je Jahr sichern.

## 6. Gestaltung

Farben und Schriften sind an die Praxis-Website angeglichen (Praxisgrün `#16653f`,
Serifenschrift für Überschriften). Es werden **keine externen Schriften oder Skripte**
geladen – beim Aufruf verlässt keine Anfrage den Praxis-Server.

## 7. Hinweise zu den Feiertagen

Die Feiertage werden aus dem Bundesland berechnet (Ostern nach Gauß, daraus Karfreitag,
Ostermontag, Christi Himmelfahrt, Pfingstmontag, Fronleichnam). Geprüft sind alle
16 Bundesländer über mehrere Jahre: Zahl und Datum der gesetzlichen Feiertage, das
Osterdatum und der Buß- und Bettag (Mittwoch vor dem 23. November, nur Sachsen).

Nicht abgebildet sind Feiertage, die **nur in einzelnen Gemeinden** gelten – Mariä
Himmelfahrt in Teilen Bayerns, das Augsburger Friedensfest und Fronleichnam in
einzelnen Gemeinden Sachsens und Thüringens. Sie stehen bewusst nicht in der Liste,
weil sonst für einen Teil der Belegschaft ein Arbeitstag verschwände, den es gibt;
unter *Einstellungen* erscheint stattdessen ein Hinweis, sobald ein solches
Bundesland eingestellt ist. Solche Tage bitte als Eintrag „Praxis geschlossen“
erfassen.

### Hamburg
Voreingestellt ist **Hamburg**: neun bundesweite Feiertage plus Reformationstag (31.10.).

Unter *Einstellungen* stehen alle Feiertage des Jahres mit Wochentag. Fallen
mehrere direkt aufeinander – etwa der 1. und 2. Weihnachtstag – erscheinen sie
als ein Zeitraum mit der Zahl der Tage. Im Monatsplan sind Feiertagsspalten
bernsteinfarben hinterlegt und im Kopf mit einem Punkt markiert; direkt unter dem
Plan stehen die Feiertage des Monats im Klartext.

### Die Farben im Plan

| | bedeutet |
|---|---|
| graublaue Spalte | Wochenende |
| bernsteinfarbene Spalte mit Punkt | gesetzlicher Feiertag |
| diagonaler Strich in einer Zelle | kein Arbeitstag **dieser Person** (Teilzeit) |
| kleines Dreieck unten rechts | halber Arbeitstag |
| schraffierte Zeile | vor dem Eintritt bzw. nach dem Austritt |
| blasse Farbfläche | Eintrag liegt auf einem Tag, der nicht mitzählt |
| gestrichelter Rahmen | beantragt, noch nicht genehmigt |

Spalten gelten für alle, Muster in einzelnen Zellen gelten nur für diese Person –
daran sind die beiden Fälle auseinanderzuhalten.

## 8. Nächste Ausbaustufen

1. Besetzungsregeln je Wochentag (mind. 1 Ärztin + 2 MFA) mit Ampel und Sperrzeiten.
2. Fristenmodul: Pflichtunterweisungen (jährlich), Strahlenschutz (5 Jahre),
   CME-Punkte, AU-Nachweise, KV-Vertretungsmeldung ab 7 Tagen Abwesenheit.
3. Dienstplan und Arbeitszeiterfassung.
