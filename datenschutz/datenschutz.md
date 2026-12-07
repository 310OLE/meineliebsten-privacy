# Datenschutzerklärung der App meineLiebsten

**Stand: Dezember 2026**

Diese Erklärung beschreibt, wie die Android-App **meineLiebsten** (Paketname `de.meineliebsten.meineliebsten`) mit Daten umgeht. Die App ist ein persönliches Rezeptbuch. Sie speichert deine Rezepte, Fotos und Einstellungen auf deinem Gerät. Ein eigenes Benutzerkonto, eine Cloud oder einen Server des Anbieters gibt es nicht.

---

## 1. Verantwortlicher

Verantwortlich im Sinne der Datenschutz-Grundverordnung (DSGVO) ist:

**Ole Toborg**  
Schumannstraße 55, 22083 Hamburg, Deutschland  
E-Mail: toborgcncpts@outlook.de

---

## 2. Was die App lokal speichert

Die folgenden Angaben bleiben im privaten Speicher der App auf deinem Gerät (unter anderem in den App-Dokumenten und in den Einstellungen des Geräts). Sie werden nicht an uns übermittelt.

### Rezepte und Buch

Titel, Zutaten, Zubereitung, Portionen, Dauer, Datum, Abschnitte, Favoriten, Tipps (Verbesserungen/Specials), Anordnung und Layout. Außerdem ein optionaler Entwurf, wenn du ein weiteres Rezept anlegst, während die kostenlose Anzahl noch nicht freigeschaltet ist. Die Daten liegen in einer Datei `meineliebsten.json` im Dokumentenverzeichnis der App.

### Fotos (Polaroids) und Profilbild

Fotos, die du mit der Kamera aufnimmst oder aus der Galerie auswählst, werden als Kopie im Ordner `meineliebsten_photos` im Dokumentenverzeichnis der App gespeichert. Das gilt auch für ein optionales Buch-Profil (Name und rundes Profilbild, einschließlich eines verkleinerten Originals zum nachträglichen Zuschneiden). Beim Profil handelt es sich um eine freiwillige, rein lokale Angabe, kein Benutzerkonto.

### Einstellungen und letzter Ort im Buch

Auf dem Gerät werden gespeichert: Sprache (Deutsch oder Englisch), Anzeigemodus (Hell, Dunkel oder Homescreen-Hintergrund), der zuletzt geöffnete Ort im Buch sowie, falls du die Vollversion gekauft hast, ein lokaler Vermerk zum Kaufstatus (`owned` oder `pending`).

### Zwischenspeicher

Wenn du der App eine Sicherungs- oder Rezept-Datei schickst (Teilen oder „Öffnen mit“), legt die App eine vorübergehende Kopie im Cache des Geräts ab, um die Datei lesen zu können.

Die Suche, der Portionsrechner, die Startanimation und die PDF-Erstellung laufen nur auf dem Gerät. Dafür werden keine Daten ins Internet gesendet.

---

## 3. Kamera, Galerie und Dateien

Zum Hinzufügen von Polaroids kannst du die Kamera oder die Galerie nutzen. Für das Buch-Profil wird ein Bild aus der Galerie verwendet. Die App nutzt dafür die Systemauswahl von Android (Kamera-App bzw. Fotoauswahl). In der uns vorliegenden Android-Konfiguration ist außer der Internet-Berechtigung keine eigene Kamera- oder Speicherberechtigung eingetragen; die Auswahl erfolgt über die Systemdialoge.

Die App erhält nur die Bilder, die du ausdrücklich auswählst, und speichert sie lokal als Kopie. Originale in deiner Galerie bleiben unangetastet, sofern du sie nicht selbst überschreibst.

Zum Import einer Sicherung kannst du eine Zip-Datei über die System-Dateiauswahl wählen.

**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Nutzung der App-Funktionen, die du anstößt).

---

## 4. Rezept aus einem Link

Wenn du „Aus Link“ verwendest oder eine Rezeptseite aus dem Browser an die App teilst, lädt die App die von dir angegebene Adresse **direkt von deinem Gerät**. Es gibt keinen eigenen Server und keinen Proxy des Anbieters dazwischen.

Die App liest öffentlich sichtbares Rezept-Markup (Schema.org/Recipe, typischerweise JSON-LD) und kann optional das erste Rezeptbild von derselben Seite herunterladen und lokal als Polaroid ablegen. Speichern geschieht erst, nachdem du den Entwurf im Formular geprüft und bestätigt hast.

Dabei erfährt die aufgerufene Website mindestens deine IP-Adresse und, dass die Seite angefragt wurde. Die App sendet einen gewöhnlichen Browser-ähnlichen User-Agent. Ob die Verbindung verschlüsselt ist, hängt von der Adresse ab (https oder http), die du eingibst oder teilst.

Für den Umgang mit deinen Daten auf jener Website gilt deren eigene Datenschutzerklärung, nicht diese. Wir haben keinen Einfluss darauf, welche Seiten du lädst.

**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (von dir angeforderte Import-Funktion).  
**Berechtigung:** Die App benötigt die Android-Berechtigung `INTERNET`, unter anderem für diesen Abruf.

---

## 5. Sichern, Teilen und Importieren

### Sicherung des Buchs

Unter Einstellungen kannst du eine Sicherung exportieren (Zip-Datei mit Rezepten, Fotos, optionalem Buch-Profil und einem eventuellen Entwurf). Auf Android öffnet sich dafür das System-Teilen-Menü. Du entscheidest, wo die Datei landet (zum Beispiel Dateien-App, E-Mail oder ein Messenger). Die App lädt die Sicherung nicht in eine Cloud des Anbieters.

### Ein Rezept teilen

Du kannst ein einzelnes Rezept als App-Paket (Zip) oder als PDF weitergeben. Auch hier erscheint das System-Teilen-Menü. Im App-Paket können – wenn du ein Buch-Profil angelegt hast – dein Profilname und ein kleines Absenderbild enthalten sein, damit die empfangende Person sieht, von wem das Rezept kommt. Ein Favoriten-Stern wird nicht mitgeschickt.

### Import und Zusammenführen

Du kannst eine Sicherung oder ein empfangenes Rezept-Paket öffnen oder über die Einstellungen auswählen. Bei einer vollständigen Sicherung wählst du zwischen **Mergen** (hinzufügen) und **Ersetzen**. Ersetzen überschreibt die Rezepte und Fotos auf dem Gerät nach einer ausdrücklichen Bestätigung. Ein einzelnes empfangenes Rezept wird zuerst in einem Prüf-Formular gezeigt und erst nach deiner Bestätigung gespeichert.

Empfangene Dateien können personenbezogene Angaben der sendenden Person enthalten (etwa einen Absendernamen und ein kleines Bild), wenn diese Person ein Buch-Profil mitgeschickt hat.

Welche Daten eine andere App (Messenger, E-Mail, Cloud-Speicher) erhält, wenn du über das Teilen-Menü eine Datei übergibst, richtet sich nach deren Bedingungen. Das ist eine von dir veranlasste Weitergabe.

**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO.

---

## 6. Vollversion und Google Play

Die App kann nach einer bestimmten Anzahl kostenloser Rezepte eine einmalige Vollversion über **Google Play Billing** anbieten (Einmalkauf, kein Abonnement). Zahlungsmittel und Kaufabwicklung liegen ausschließlich bei Google. Die App erhält keinen Zugriff auf deine Zahlungsdaten (zum Beispiel Kreditkartenummer). Sie fragt bei Google nur den Kaufstatus ab und merkt sich lokal, ob die Vollversion erworben oder ein Kauf noch ausstehend ist. Die Freischaltung gilt auch offline; bei einer Rückerstattung kann der lokale Status später wieder begrenzt werden. Rezepte werden dabei nicht gelöscht.

„Kauf wiederherstellen“ prüft denselben Status über dein Google-Konto bei Play. „Code einlösen“ öffnet die Einlöse-Seite von Google Play (`https://play.google.com/redeem`), bevorzugt in der Play-App, sonst im Browser.

Google Ireland Limited bzw. die jeweils für dich zuständige Google-Gesellschaft verarbeitet die für den Kauf nötigen Daten in eigener Verantwortung bzw. als Anbieter des Stores. Es gilt die Datenschutzerklärung von Google, derzeit unter  
[https://policies.google.com/privacy](https://policies.google.com/privacy).

**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Durchführung des Kaufs und der Freischaltung).  
Die Berechtigung `INTERNET` wird auch für die Verbindung mit Google Play genutzt.

---

## 7. Was die App nicht tut

Die App

- legt **kein Konto** bei uns an und hat **keine eigene Cloud** und **keine Synchronisation** über unsere Server (es gibt keine solchen Server),
- enthält **keine Werbung**, **keine Analyse- oder Tracking-Werkzeuge** und **keine Absturzberichte** an uns,
- liest **keinen Werbe- oder Geräteidentifikator** aus, den wir nutzen würden,
- sendet uns **keine Nutzungsstatistiken**.

Der optionale Anzeigemodus „Homescreen-Hintergrund“ macht das App-Fenster durchsichtig, damit der vom System gezeigte Hintergrund (auf neueren Geräten unscharf) hinter dem Buch sichtbar ist. Die App kopiert diesen Hintergrund nicht in ihren Speicher und wertet ihn nicht aus.

---

## 8. Speicherdauer und Löschen

Die lokalen Daten bleiben gespeichert, solange die App installiert ist und du sie nicht selbst löschst.

Du kannst einzelne Rezepte und deren Fotos in der App löschen, Fotos in einem Rezept entfernen sowie Name und Bild des Buch-Profils ändern oder entfernen. Eine Sicherung mit der Option „Ersetzen“ überschreibt den bisherigen Buchinhalt. Ein vollständiges „Alles löschen“ innerhalb der App gibt es darüber hinaus nicht; mit dem **Deinstallieren** der App entfernt Android in der Regel den privaten App-Speicher (Rezepte, Fotos, Einstellungen, Kaufvermerk und Cache).

Sicherungen, PDFs oder Rezept-Pakete, die du bewusst an einem anderen Ort oder in einer anderen App gespeichert oder verschickt hast, bleiben davon unberührt. Die dortige Löschung liegt bei dir bzw. bei dem jeweiligen Dienst.

Ein Kauf der Vollversion bleibt an dein Google-Konto bei Play gebunden. Nach einer Neuinstallation kannst du ihn über „Kauf wiederherstellen“ zurückholen.

---

## 9. Diese Webseite

Diese Datenschutzerklärung wird als statische Seite über GitHub Pages bereitgestellt. Wir setzen hier **keine eigenen Cookies, Tracker, Schriftarten oder Skripte** von Dritten ein. Beim Aufruf kann der Betreiber der Seiteninfrastruktur (GitHub, Inc.) technische Verbindungsdaten wie die IP-Adresse in Serverprotokollen verarbeiten. Dafür gilt die [Datenschutzerklärung von GitHub](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).

---

## 10. Ihre Rechte

Soweit die DSGVO auf die Verarbeitung zutrifft, stehen Ihnen insbesondere zu:

- Auskunft (Art. 15 DSGVO)
- Berichtigung (Art. 16 DSGVO)
- Löschung (Art. 17 DSGVO)
- Einschränkung der Verarbeitung (Art. 18 DSGVO)
- Datenübertragbarkeit (Art. 20 DSGVO)
- Widerspruch gegen eine Verarbeitung auf Grundlage von Art. 6 Abs. 1 lit. f DSGVO (Art. 21 DSGVO)

Weil die Rezeptdaten auf Ihrem Gerät liegen, können Sie die meisten dieser Rechte unmittelbar in der App ausüben (Einsehen, Ändern, Löschen, Exportieren). Für Anfragen, die uns erreichen sollen, schreiben Sie an toborgcncpts@outlook.de.

---

## 11. Beschwerde bei einer Aufsichtsbehörde

Sie haben das Recht, sich bei einer Datenschutz-Aufsichtsbehörde zu beschweren (Art. 77 DSGVO), insbesondere in Ihrem Wohnsitzland. Zuständig für den Verantwortlichen in Hamburg ist:

**Der Hamburgische Beauftragte für Datenschutz und Informationsfreiheit (HmbBfDI)**  
Ludwig-Erhard-Straße 22, 20459 Hamburg  
https://datenschutz-hamburg.de  
E-Mail: mailbox@datenschutz.hamburg.de

---

## 12. Kinder

Die App richtet sich an Personen, die ein eigenes Rezeptbuch führen. Sie ist nicht dazu bestimmt, personenbezogene Daten von Kindern unter 16 Jahren gezielt zu erheben. Ein eigenes Registrieren ist nicht vorgesehen. Wenn Sie die App einem Kind zur Verfügung stellen, achten Sie bitte darauf, welche Rezepte, Fotos und Links verwendet werden.

---

## 13. Änderungen

Wenn sich der Umgang mit Daten wesentlich ändert, wird diese Erklärung aktualisiert und mit einem neuen Stand versehen. Die jeweils aktuelle Fassung finden Sie unter dieser Adresse.

---
