# neuer Prototyp

1. Gewonnene Parameter:

<table>
 <tr>
  <th>Sektion</th>
  <th>Emotionsvektor mit Summen (Anger, Anticipation, Disgust, Fear, Joy, Sadness, Surprise, Trust, Positiv, Negativ)</th>
  <th>Umgebungsvektor mit Booleans (Regen, Fluss, Büsche, Donner, ...) </th>
  <th>Tier A, Anzahl an Erwähnungen</th>
  <th>Tier B, Anzahl an Erwähnungen</th>
  <th>Tier C, Anzahl an Erwähnungen</th>
  <th>Name A, Anzahl an Erwähnungen</th>
  <th>...</th>
 </tr>
 <tr>
  <td>1</td>
  <td>(10, 4, 3, 39, 14, 6, 9, 15, 23, 17)</td>
  <td>(0, 0, 1, 0, 1, 0, 0, ..)</td>
  <td>3</td>
  <td>0</td>
  <td>1</td>
  <td>2</td>
  <td>...</td>
 </tr>
 <tr>
  <td>2</td>
  <td>(9, 0, 20, 1, 3, 50, 3, 0, 11, 12)</td>
  <td>(1, 0, 0, 0, 1, 1, 0, ..)</td>
  <td>1</td>
  <td>5</td>
  <td>0</td>
  <td>0</td>
  <td>...</td>
 </tr>
</table>

***

2. Außerdem aus dem Tier/Berufe-Lexikon, übernommen als Übergabeparameter zur Erzeugung des jeweiligen, musikalischen Themas:
<table>
 <tr>
  <th>Tier/Beruf</th>
  <th>Größe/Alter (0-10)</th>
  <th>Charakter (0=Gut, 1=Böse)</th>
 </tr>
 <tr>
  <td>Wolf</td>
  <td>6</td>
  <td>1</td>
 </tr>
 <tr>
  <td>Ente</td>
  <td>3</td>
  <td>0</td>
 </tr>
 <tr>
  <td>Biene</td>
  <td>0</td>
  <td>0</td>
 </tr>
</table>

***

3. Parameter zur Erzeugung der Grundmelodie:
* Emotionsvektoren pro Sektion (siehe oben)

***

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