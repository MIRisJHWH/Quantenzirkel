---
layout: default
title: Kapitel 9
---
# Musikbearbeitung
Das Programm soll auch in der Lage sein, mittels Foutier-Transformation zu erlernen, wie ein Instrumnet 'klingt'. Wenn der Agent also das Spektrum eines Liedes hat, dann kann er es analysieren und sagen, welche musikalischen Komponenten auf dem Track zu hören sind. Das kann er indem er eine Extremalwertaufgabe löst, nach der das Spektrum so mit Instrumenten aufgefüllt wird, dass der Überlapp von Lied und erlernten Instrumenten maximal wird. 
Ich dachte auch dabei daran, das Feld respektive das Spektrum zu kodieren und quantenmechanisch zu erfassen. Es geht darum Block-Kugeln bzw. Bloch-Kreise, die ein Qubit im Komplexen bzw. im Reelen beschreiben zu verwenden, um die klassischen Daten zu erfassen. Dafür wird ein hexagonales grid über die Daten gelegt und die klassischen Pegelwerte entsprechen dann einem quantenmechanischen Weg und nicht mehr nur einem Vektor. Das war auch der entscheidende Ansatz, der mir einst kam. Mit einem Quantencomputer Wege, wie wir sie aus der Quantenfeldtheorie kennen, zu berechnen. Wenn es also möglich sei, quantenfeldtheoretische Wege mittels Quantencomputing zu evaluieren, dann stünden neue ungeahnte Wege offen.

In diesem Beispiel wäre der Weg, den die klassischen Daten im zweidimensionalen (Fourierspektrum) bilden, eindeutig und führt dazu, allgemeinhin fouriertransforrmative Daten, also alle Daten, die sich fouriertransformieren lassen, quantentechnisch zu erfassen. Im nächsten Schritt geht es dann darum, Berechnungen wie ein neuronales Netzwerk auf die Daten anzuwenden.

Zur Musikbearbeitung ist es zielführend, wenn das Fourierslice als Wellenvektor 
$$
\ket{\psi_i} = \sum^{N-1}_j a_j \ket{j}
$$
dargestellt wird. In dieser Formel sind die Einträge des Wellenvektors $$\ket{\psi_i}$$ gerade die Pegel des klassischen Fouriersignals bzw. eines Schnitts $i$. Über die $j$ wird summiert, sodass die Basisvektoren $$\ket{0}, \ket{1}, \ket{2}, \ket{3}, ...$$ die Auflösung des Signals bestimmen. Ist die Frequenz also in 1000 Werte unterteilt, läuft $j$ bis 999.

Jetzt geht es weiter; die Lösung des Algorithmus bzw. der Maschine wird durch ein lineares Gleichungssystem dargestellt.

$$M \begin{pmatrix} \ket{\text{Gitarre}} \\ \ket{\text{Gesang}} \\ \ket{\text{Trompete}} \\ . \\ . \\ . \end{pmatrix} = \begin{pmatrix} \ket{\psi_1} \\ \ket{\psi_2} \\ \ket{\psi_3} \\ . \\ . \\ . \end{pmatrix},$$

wobei die Slicedicke respektive die Größe des maximalen Parameters $i_{max}$ bestimmt wie das Programm die Matrixelemente von $M$ bestimmt. Es muss sich also um einen Quantenparallelismus handeln: Zuerst berechnet der Quantencomputer alle Möglichkeiten der Instrumentalbelegung maximaler Slicedicke also $i_{max}=1$ - ein Slice. Der Quantencomputer erhält daraufhin maximal viele Lösungen des Gleichungssystems, welches dann wie folgt ausieht:

$$m_{11} \ket{\text{Gitarre}} + m_{12} \ket{\text{Gesang}} + m_{13} \ket{\text{Trompete}} + ... = \ket{\psi_1}$$

Die $m_{ij}$ bestimmen hierbei die Anzahl der Wiederholungen eines Instrumentalteils, z.B. in dem Song kommt 100 mal das c ein gestirchen auf der Gitarre vor. Dann wäre für die Slicedicke 1 $m_{11}=100$. Damit das so funktionieren kann, muss es eine Datenbank geben, die groß genug ist und alles enthält. Vom leisesten Ton bis zum kompliziertesten Riff.

Doch halt! Es naht Rettung. 

Wenn es doch möglich wäre, fertig aufgenommene Lieder als Grundbasis für die, wie ich es hier nenne 'Samples', zu verwenden. Ein 'Sample' wäre z.B. $\ket{\text{Gitarre}}$. Es handelt sich also auch hier um einen lernenden Algorithmus, der in irgendeiner Form Lieder zerstückelt und die einzelnen Parts in vielfältiger Auflösung respektive Slicedicke abspeichert. Der Algortihmus muss außerdem unterscheiden können, wie er im einzelnen die 'Samples' zusammenführt. Denn er kann ja nicht den Gitarrenpart beliebig klein zerstückeln und dann einen Teil von Trompete zusammenmischen, um dann Bassdrum zu erhalten.
