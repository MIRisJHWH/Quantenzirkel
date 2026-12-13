---
layout: default
title: Kapitel 9
---
# Musikbearbeitung
Das Programm soll auch in der Lage sein, mittels Foutier-Transformation zu erlernen, wie ein Instrumnet 'klingt'. Wenn der Agent also das Spektrum eines Liedes hat, dann kann er es analysieren und sagen, welche musikalischen Komponenten auf dem Track zu hören sind. Das kann er indem er eine Extremalwertaufgabe löst, nach der das Spektrum so mit Instrumenten aufgefüllt wird, dass der Überlapp von Lied und erlernten Instrumenten maximal wird. 
Ich dachte auch dabei daran, das Feld respektive das Spektrum zu kodieren und quantenmechanisch zu erfassen. Es geht darum Block-Kugeln bzw. Bloch-Kreise, die ein Qubit im Komplexen bzw. im Reelen beschreiben zu verwenden, um die klassischen Daten zu erfassen. Dafür wird ein hexagonales grid über die Daten gelegt und die klassischen Pegelwerte entsprechen dann einem quantenmechanischen Weg und nicht mehr nur einem Vektor. Das war auch der entscheidende Ansatz, der mir einst kam. Mit einem Quantencomputer Wege, wie wir sie aus der Quantenfeldtheorie kennen, zu berechnen. Wenn es also möglich sei, quantenfeldtheoretische Wege mittels Quantencomputing zu evaluieren, dann stünden neue ungeahnte Wege offen.

In diesem Beispiel wäre der Weg, den die klassischen Daten im zweidimensionalen (Fourierspektrum) bilden, eindeutig und führt dazu, allgemeinhin fouriertransforrmative Daten, also alle Daten, die sich fouriertransformieren lassen, quantentechnisch zu erfassen. Im nächsten Schritt geht es dann darum, Berechnungen wie ein neuronales Netzwerk auf die Daten anzuwenden.

Zur Musikbearbeitung ist es zielführend, wenn das Fourierslice als Wellenvektor 

$$\ket{\psi_i} = \sum^{N-1}_j a_j \ket{j}$$

dargestellt wird. In dieser Formel sind die Einträge des Wellenvektors $$\ket{\psi_i}$$ gerade die Pegel des klassischen Fouriersignals bzw. eines Schnitts $i$. Über die $j$ wird summiert, sodass die Basisvektoren $$\ket{0}, \ket{1}, \ket{2}, \ket{3}, ...$$ die Auflösung des Signals bestimmen. Ist die Frequenz also in 1000 Werte unterteilt, läuft $j$ bis 999.
