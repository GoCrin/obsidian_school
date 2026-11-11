Einsatz der Algorithmen: **K-Means**, **DBScan** & **K-Nearest-Neighbor**

## Abstände & Distanzen
Merkmale / Features spannen einen Raum auf. Zur besseren Vorstellung 2D/3D

Punkte im raum → (bedeuten) Abstände messen

auch Wörter werden in einen Vektor umgerechnet z.B. Word2Vec ein Model für die Verarbeitung von Sprache

"König" + "Sohn" => "Prinz" + "Mädchen" => "Prinzessin"

## Distanzmetrik

![[Pasted image 20261006084702.png]]

$$dist_{Euklid} = \sqrt{\Delta x^2 + \Delta y^2}$$
$$dist_{Manhattan} = \Delta x + \Delta y$$
Cosinus-Ähnlichkeit (Cosine-Similarity)
$$sim_{cos} = cos(\theta) = \frac{a \cdot b}{||a|| \cdot ||b||} = \frac{a_x \cdot b_x + a_y \cdot b_y}{\sqrt{a_x^2 + a_y^2} \cdot \sqrt{b_x^2 + b_y^2}}$$
$||x||$ … euklidischer Abstand zum Nullpunkt

$sim_{cos} \uparrow$ ... sehr ähnlich (Fernrohr wenig bewegen!)
$sim_{cos} \downarrow$ ... unähnlich

Praxiseinsatz von $sim_{cos}$ bei Bag-of-Ward-Verfahren, ob zwei Vektoren (unabhängig von ihrer Länge) in die gleiche Richtung zeigen

![[Pasted image 20261006090431.png|198]]

"Heute scheint die Sonne."
"Heute schein die Sonne besonders stark."

Das Ganze geht mit sehr vielen Dimensionen (n Dimensionen)

Hinweis zu Cosinus-Distanz:
$$dist_{cos}(a,b) = 1 - sin_{cos}(a,b)$$

## Normalisierung
Flugzeug
- Merkmale
	- Rechweite 5765 km - 15200 km
	- Länge 37 m - 73 m

Viele Algorithmen reagieren "**allergisch**" auf derartige Unausgewogenheiten!

==Z-Sore:== (auch Z-Wert, Standard-Scaler)
$\sigma$ ... Standardabweichung (durchschnittliche Abweichung zum Mittelwert)
$$Z = \frac{x_i - \overline{x}}{\sigma}$$
- Z-Wert
- Standard-Scaler
$$\sigma = \sqrt{\frac{1}{n -1} \sum^N_{i=1}(x_i - \overline{x})^2}$$

Wie viele Standardabweichungen vom Mittelwert entfernt!

Hinweis zu zip
2D:
$A[a_x, a_y]$
$B[b_x, b_y]$
$[(a_x, b_x), (a_y, b_y)]$

3D:
$A[a_x, a_y, a_z]$
$B[b_x, b_y, b_z]$
$[(a_x, b_x), (a_y, b_y), (a_z, b_z)]$

im Notebook: i = x, y oder z
bzw. für N Dimensionen i = 1, 2, 3, ... N

---

Der Durschnitts-Nachbar K-Means ist ein konkreter Algorithmus zur Bildung von Clustern.
z.B. Farbbilder mit bis zu 16,7 Mio. Farben. ges: auf "die wichtigsten" 256 Farben zu reduzieren.

\<3 Byte blöcke zu einem Byte block\>

K-Means hilft die richtigen und wichtigen Farben zu finden!

Allgemein: egal ob Dokumente, Farben, Kundensegmente oder Gene, er gruppiert Daten.

K in K-Means legt fest wie viele Gruppen z.B. ABC Kundenanalyse → K = 3.

Allgemeiner Ablauf des Algorithmus:
1. Wie viele Gruppen (Cluster) sollen erstellt werden? **K festlegen!**
2. Erzeuge K Zentroide (Stellvertreter), die an zufällige Positionen gesetzt werden
3. Weise jeden Datenpunkt dem Zentroiden zu, der den geringsten Abstand zum Datenpunkt aufweist. -> mit euklidischen Distanz
4. Setze nun die Zentroide in das Zentrum der zugewiesenen Daten (Zentrum des Clusters = Schwerpunkt = Mittelwerte für jede Dimension)
5. Wiederhole den Vorgang, so oft du willst und brich ab, wenn sich nichts mehr ändert

=> Das Ergebnis sind die Zentroide mit Hilfe dieser Positionen können alle Datenpunkte und neue Datenpunkte und neue Datenpunkte den Gruppen zugeordnet werden.

orchideen-wien.at/was-sind-orchideen
was sind Sepale, Petale

im ML werden Merkmale mit X benennt & Labels mit Y

## DBScan-Algorithmus
Um Clustern und zum Erkennen von Ausreißern
DB = Density Based (Dichte basiert)
nicht erforderlich die Anzahl der Cluster festzulegen => ergibt sich automatisch!
nichtsdestotrotz 2 Parameter:
1. Midestanzahl von Datenpunkten (MinPts)
2. Radius $\epsilon$, definiert den Bereich, der um den Datenpunkt herum analysiert wird

Datenpunkte werden in 3 Kategorien engeteilt:
1. **Kernpunkte**: Punkte die mindestens MinPts Nachbarn innerhalb des Radius von $\epsilon$ haben.
2. **Randpunkte**: Punkte, die innerhalb des $\varepsilon$-Radius eines Kernpunkts liegen, aber selbst nicht genügend Nachbarn haben, um Kernpunkte zu sein.
3. **Rauschpunkte**: Punkte, die weder Kern- noch Randpunkte sind & als Ausreißer betrachtet werden.

![[Pasted image 20261020092107.png]]

### Ablauf

Der Algorithmus:
1. Wähle einen unbesuchten Datensatz aus.
2. Bestimme die $\varepsilon$-Nachbarschaft des Punktes - Welche Punkte sind innerhalb des Radius $\varepsilon$ vorhanden?
3. Wenn die Anzahl der gefundenen Nachbarn größer oder gleich den MinPts ist, dann makiere den Punkt als Kernpunkt & erstelle einen neuen Cluster.
4. Füge alle Punkte in der $\varepsilon$-Nachbarschaft zum Cluster hinzu
5. Wiederhole den Prozess für jeden Punkt im Cluster, bis keine neuen Punkte mehr hinzugefügt werden können.
6. Wiederhole die Schritte 1-5 bis kein Punkt mehr unbesucht ist.
7. Alle Punkte, die zu wenige Nachbarn haben um einen Cluster zu bilden sind Rauschpunkte, also Ausreißer

### Nachteile von DBScan

- wenn die Punktedichte stark variiert -> Scatter Diagramme helfen bei der Einschätzung
- Rechenaufwand ist relativ hoch
- empfindlich bei der Wahl der sogenannten "Hyperparameter": $\varepsilon$ & MinPts


### Einsatz

- Bilder auf Basis ihrer Farbintensitäten bzw. Farbwerte segmentieren
- zw Anomalieerknnung (= Ausreißererkennung) bei Finanzdaten, im Netzwerkverkehr oder in Produktionsprozessen
- Analyse von Geodaten, Erdbebendaten, Verarbeitung von Pfalnzendaten, ...

## K-Near

---

Quellen:
- "Pasted image 20261020092107.png": [www.geeksforgeeks.org](https://www.geeksforgeeks.org/machine-learning/dbscan-clustering-in-ml-density-based-clustering/)