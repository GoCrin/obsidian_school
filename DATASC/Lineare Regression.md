1\. Problem
Wir haben Gewicht und Größenmessungen von  5 Personen gesammelt und möchten das Gewicht zur Vorhersage der Größe verwenden, die kontinuierlich ist.

![[Pasted image 20261201083627.png|319]]
![[Pasted image 20261201083754.png|396]]
>Bild: y größe, x gewicht; 5 punkte

Wir passen eine Gerade an die Daten an, um Vorhersagen zu treffen

![[Pasted image 20261201083838.png|513]]
>Bild: (y größe, x gewicht; 5 punkte) Gerade (berührt keine der Punkte); Kommentar: "Wie passen wir die Gerade an?"

Wir müssen die Qualität des Modells und seiner Vorhersagen quantifiziert (= messbar bzw. zählbar machen).
Lösung: Wir machen das mit der Berechnung der ==Summer der quadratischen Residuen==\*
Residuum = Beobachtet - Vorhergesagt

![[Screenshot_20261201_084630_Samsung Notes.jpg|379]]
>Bild: (y größe, x gewicht; 5 punkte; Gerade) Vertikale Linien von jedem Punkt zur Gerade, diese Linien sind die Residuen



\* eng. Sum of Squared Residuals (SSR)
$$SSR = \sum_{i=1}^n(Beobachtet_i - Vorhergesagt_i)^2$$
SSR kann für alle Arten von Modellen berechnet werden: elliptisch, sinusförmig, ...

==2 Probleme== mit SSR
1\. Abhängig von der ==Anzahl== der ==Datenpunkte== (z.B n=3 vs. n=5)
Lösung:
Verwendung von Mean Squared Error (MSE) (der mittlere quadratische Fehler)
$$MSE = \frac{SSR}{n}$$
2\. Abhängig von der ==Maßeinheit== der ==Datenpunkte== (z.B mm vs m)
Lösung:
Verwendung von $R^2$
a) SSR oder MSE um den durchschnittlichen Körpergrößenwert berechnet

![[Screenshot_20261201_090803_Samsung Notes.jpg|399]]
>Bild gerade parallel zu x

b) SSR oder MSE für das Modell, das uns interessiert

![[Screenshot_20261201_090803_Samsung Notes 1.jpg|329]]
>Bild gerade nicht mehr horizontal

$R^2$ zwischen 0 und 1 werden als Prozentsätze interpretiert. Je näher bei 1, desto besser passt das Modell zu den Daten im Vergleich zum Mittelwert der y-Achse.

Andere Erklärung: $R^2 = 0,9$: Das Modell erklärt 90% der Streuung. $R^2 = 0,2$: Das Modell erklärt nur 20% der Streuung.

$$R^2 = \frac{SSR(Mittelwert) - SSR(Gerade)}{SSR(Mittelwert)}$$

Denkaufgabe
1\. Wie groß ist $R^2$, wenn SSR für Mittelwert und Modell gleich gut or gleich schlecht ist?
Antwort: 0

2\. Wie groß ist $R^2$, wenn das Modell eine angepasste Gerade ist?
Antowrt: 1

$R^2$ kann sowohl mit SSR als auch mit MSE berechnet werden. Leite math. her.

==p-Wert==, um zu quantifizieren, wie viel ==Vertrauen== wir in die Werte von $R^2$ zur Zusammenfassung von Daten haben sollten.

Der p-Wert hilft uns einzuschätzen, ob der gefundene Zusammenhang statistisch signifikant ist oder nur zufällig entstanden ist.

<u>Interpretation</u>:

| p-Wert    | Interpretation                     |
| --------- | ---------------------------------- |
| p < 0,01  | sehr stark statistisch signifikant |
| p < 0,05  | statistisch signifikant            |
| p >= 0,05 | nicht statistisch signifikant      |

$R^2$ und p-Wert beantworten daher 2 unterschiedliche Fragen:

> [!Note] $R^2$
> Wie gut erklärt unser lineares Modell die beobachteten Daten?

> [!NOTE] p-Wert
> Gibt es eine ausreichende statistisch Signifikanz dafür , dass überhaupt ein linearer Zusammenhang besteht?

<u>Beispiel Schülerdaten</u>:
"Hat die Lernzeit einen Einfluss auf das Testergebnis?"
lineare Regression liefert:
$R^2$ 0,85
85% Erklärungskraft

p-Wert
0,002
statistisch signifikant