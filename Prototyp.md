# 28.11.2017

## Prototyp mit fünf Tiermelodien: Wolf, Fuchs, Vogel, Frosch, Pferd

### Erste Iteration (bis 14.12.2017):

**Josef:**
* Jedes `Tier` hat ein `eigenes Thema`, das `zwei Takte` lang ist.
  * Für jedes Tier wird eine `eigene Definition` für das Thema geschrieben.
  * Jedem Tier wird ein eigenes Instrument zugewiesen.
  * Wir bleiben auf der kompositorischen Ebene (keine Klangsynthese, nur Midi).
* Die Themen werden dem `Auftreten des jeweiligen Tieres entsprechend` im Stück erscheinen.
* Die `Wortanzahl` des Textes definiert die Anzahl der `Sektionen`. (Bsp. 500 Wörter = 10 Sektionen, 1000 Wörter = 12 Sektionen, ...)

**Jiani:**
* `Wetter` und `Umgebung` werden durch Geräusche aus einer (selbsterstellten) Bibliothek als Atmosphäre eingebunden.
  * Wir filtern Wetterbegriffe über ein `Lexikon`.

**Isabell:**
* Forschung: Anpassungen der `Stanford NLP-Classifier` für Namenserkennung
* Erkennung der `Stimmung/Gefühlslage` mithilfe einer Bibliothek/eines Lexikons
  * mögliche Bibliothek: NRC Word-Emotion Association Lexicon

***

### Erweiterungen für zweite Iteration:
* Erweitern der Übergabeparameter durch das Einbinden von `Toden, Nahrungsaufnahme, Waffen, Emotionen, Charaktereigenschaften, Tageszeiten`.
* `Grundmelodie`, die immer ertönt und untermalt.
* `Orte` werden wie `Wetter` und `Umgebung` eingebunden.

***

Später möglich:
* Erkennung von Eigennamen durch **Stanford NLP**
* Erkennung und Erzeugung Geräuschkulisse durch **AuMe** (http://audiometaphor.ca)