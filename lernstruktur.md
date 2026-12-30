---
layout: default
title: Kapitel 4
---
# Lernstruktur quantenmechanisch
Es ist jetzt so, dass für die Pipeline eine geeignete Lernstruktur etabliert werden soll. Dafür wird der Einfachheit halber angenommen, dass die Befragung lediglich über 0en und 1en läuft: Der Befragte soll lediglich entscheiden, die bereitgestellten Lieder sind sich ähnlich bzw. unähnlich und keine Werte dazwischen.
Es wird also lediglich das Betragsquadrat verfolgt:

$$\lvert \braket{A\vert B}\rvert^2 = 0 \text{ unähnlich; }$$
$$\lvert \braket{A\vert C}\rvert^2 = 1 \text{ ähnlich.}$$

Lied A und B sind verschieden, wohingegen Lied A und C ähnlich klingen.
Der leitende Gedanke war nun, die Datensätze sprich Labels etwaig Befragungen interferierten nun miteinandner. Die Art und Weise wie die Datensätze sprich Datensatz 1: (1,0,0,0,1,1,0,0,1), Datensatz 2: (0,1,1,1,0,1,0,1,1), wobei in diesem Beispiel die 1en für ähnlich stehen und die 0en für unähnlich/verschieden, miteinander interferieren, werde durch ein neuronales Gewicht bestimmt. Es sind außerdem komplexwerrtige Räume denkbar. Der lernende Algorithmus schluckt lediglich, die gelernten Parameter respektive Datensatz 1 / Datensatz 2. Vielleicht hilft die Anschauung einer hochdimensionalen Bloch-Hyperkugel, die durch den Datensatz aufgespannt werde. Zwei Lieder / Bloch-Kugeln interferierten nun miteinander. Die Frage, die nun offen steht ist lediglich, wie ein (Quanten)-neuronales Neztzwerk diese Interferenzen durch ein geeignetes Gewicht erlernen kann.

$$(\bra{A})+\bra{B})(\ket{A}+\ket{C});$$
$$=\braket{A\vert A} + \braket{A\vert C} + \braket{B\vert A} + \braket{B\vert C}$$

oben dargestellt ist eine Wahrscheinlichkeitsamplitude wie wir sie ähnlich finden könnten. Die einzelnen Amplituden können gemessen/erfragt werden. Der Datensatz gibt Aufschluss darüber, welche Werte 0 oder 1 die entsprechenden Amplituden besitzen. Oben wird die Interferenz dargestellt, wie zwei Lieder interferieren könnten und das jeweilige Ergebnis.

Ein abstraktes Beispiel soll veranschaulichen wie es gemeint ist; es handelt sich um eine mit Inkscape erstellete Grafik.

<img src="Datentensor.svg" alt="Datentensor" style="width: 500px; height: auto; margin: 50px auto; display: block;">

Für die Lernstruktur kann ein hexagonales Netzwerk angenommen werden. Die Knoten sind gemäß eines hexagonalen Gitters angeordnet (Blume des Lebens). Die Verbindungsstellen sind die Funktionen, die allesamt miteinander verschachtelt sind. Zusätzlich kommt es zur Berechnung von Gradienten und mithilfe des gradient descent Verfahrens kann das organische Netzwerk lernen, Verbidnungen zu stärken bzw. zu schwächen. Der mehrdimensionale Quantenparallelismus bietet hiebei die Möglichkeit Knoten bzw. Neuronen mehrere Werte zuzuschreiben, da der Gradient von Weg A nach B nach D der gleiche sein muss wie von A nach C nach D, das aber für ein allgemeines neuronales Netzwerk nicht gegeben ist.




