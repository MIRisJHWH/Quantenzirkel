---
layout: default
title: Kapitel 11
---
# Farben und Töne
Farben und Töne entstehen in unseren Köpfen, wenn wir also der Frage nachgehen wollen, was genau der Zusammenhang zwischen Farben und Tönen ist, hilft es ungemein sich von Standpunkt der Information zu nähern.
Es geht auch um die Frage, ob Schönheit gemessen werden kann.
Eine Prozedur könnte lauten:
Der Algorithmus schneidet aus dem gen. Code die Merkmale heraus. die für das Aussehen des Gesichts stehen; dann soll ein neuronales Netzwerk mit genau diesen Daten gefüttert werden; als Cost wird das Ausmaß an Schönheit berechnet:
Es gibt eigentlich nur 3 Werte:

$$\braket{\text{Andrew} \vert \text{Lara}} = 1 \text{, Andrew und Lara sind ähnlich schön},$$

$$\braket{\text{Andrew} \vert \text{Lara}} = 0 \text{, Andrew und Lara zeigen keine gemeinsamen Schönheitsmerkmale},$$

$$\braket{\text{Andrew} \vert \text{Lara}} = -1 \text{, Andrew und Lara sind einander asymmetrisch schön},$$

die Hypothese laute nun, es gebe verschiedene Arten der Schönheit, also Schönheit bewegt sich eher innerhalb eines hochdimensionalen Raumes (Hilbertraum!) und weniger entlang eines Zahlenstrahls. Die Struktur dieses Hilbertraums kann dann ebenfalls mittels einer Hauptkomponentenaalyse ermittelt werden. Sodass schon klar ist, welche Bereiche des Raumes schön sind und welche weniger schön, rein technisch gesehen. Es ist dann eine Gram-Matrix auszustellen, die die Skalarprodukte (im Reellen, fake quantum!) bzw. deren Quadrat (im Komplexen, real quantum!) enthält. Fake quantum und real quantum lassen sich beide mit einem Quantencomputer handeln, wobei die Bloch-Kugel bei 'fake quantum' zu einem Kreis reduziert wird. Dann gelten auch die normalen Skalarprodukte der üblichen Gram-Matrix, sonst eher Betragsquadrate mit dem Verlust der negativen Skala. Somit blieben für den komplexen Fall mit Betragsquadraten,

$$\vert \braket{\text{Andrew} \vert \text{Lara}} \vert^2 \in \{0,1\},$$ 

zwei Werte übrig.

Man denke,der Algorithmus ließe sich auch mit Rohdaten füttern, nämlich Bildern:

$$\ket{\psi}= C_{xy} \ket{x}\ket{y},$$

Pixels: schwarz, weiß! Angelehnt an den Kapitel 9 : [Musikbearbeitung](Musikbearbeitung.md), $\ket{\psi}=\sum_{ij}C_{ij}\ket{ij}.$

Ich habe eine eigene Farblehre entwickelt, die auf den Farbzusammenhängen des Regenbogens beruht. Ich habe sie jetzt nicht griffbereit, aber es geht darum, dass es Farbhierarchien gibt.

Genom, Gehirn und Psyche sind Unterräume eines größeren Raums. Man könnte den Raum 'Mensch' nennen. Wahrscheinlich gibt es noch weitere Unterräume. Der Algorithmus kann über eine Spektralzerlegung/Hauptkomponentenanalyse diese Räume bestimmen.

Zu Tanz und Bewegung und der Information; es gibt 'gute' und 'schlechte' Bewegungen. Das hat etwas damit zu tun, was als schön empfunden wird. Was ist Schönheit? Die guten Bewegungen sind zugleich die gesunden, das meint, dass der Tanz ohne Verletzungen von statten geht. In der Schönheit liegt ein Heilungspotential.

Was Farben und Töne gemein haben, ist ihre Wellennatur. Genauso wie Licht aus elektromagnetischen Wellen besteht, bestehen auch Töne aus Schallwellen. Der Kunst bzw. der Musik können wir eine Größe namens Komplexität aufzwingen, die misst wie komplex, wir vereinfachen uns auf den musikalischen Fall, Musik ist. Dafür werden abermals die Fourier-Spektren herangezogen. Die Frage die nun im Raum steht, ist wie wir Komplexität definieren bzw. berechnen können. Ein Ansatz könnte lauten Komplexität in einer Matrix zu speichern. Folgt Ton d auf c ist das Stück komplexer als folgte Ton c asuf c. Und so kann für jede Tonfolge eine Komplexitätsmatrize aufgestellt werden. Verkehrt erscheint es mir jedenfalls nicht, als Matrize für die Übergänge gerade die Verhältnisse der Schwingungen also der Frequenzen zu verwenden. Wir haben dann für schnelle Lieder genau gleich viel Komplexität wie für langsame. Das Tempo fließt in die Komplexität nicht ein. Dafür ist dann ein andere Größe namens Rythmik zuständig. Die Größen Komplexität, Rythmik und Euphonie sind natürlich nicht gänzlich unabhängig voneinander, doch hoffe ich durch dieses Dreibein die musikalische Welt möglichst effizient abzubilden. Der Gedanke kam mir, als mir bewusst wurde, dass es nicht ausreichte einfach nur Spektren also das Rohamterial miteinander zu vergleichen. Denn rythmisch passiert ja auch noch etliches, z.B. eine laid back Rythmugitarre gibt einen ganz anderen Charakter als eine Push forward E-Gitarre. Aspekte, die über reine Histogramme bzw. Analyste spektraler Verteilungen hinausgehen. Ähnlich ist es mit der Komplexität, die ja musiktheoretisch ihre WUrzeln hat. Ich denke auch, dass es im Rahmen der Komplexität von Nutzen sein könnte, die Abfolge von Tönen über ein gewisses Zeitfenster bzw. ein Beatintervall zu bemerken. Denn es verhält sich doch so, dass Töne die vielleicht zwei oder drei Schläge vielleicht noch weiter zurückliegen auch den Charakter des gegenwärtigen Tons mit begreifbar macht. Es wird also eine Komplexitätsmatrize $A$ aufgestellt, die als Einträge die 'Wahrscheinlichkeiten' der Tonabfolge trägt. Dabei sind die Töne mit stark abweichendem Frequenzverhältnis von 1 besonders 'unwahrscheinlich' und tragen besonders stark zur Komplexität bei. Vielleicht ist es in diesem Zuge auch sinnvoll von onsets zu sprechen. Also erhält die Größe Komplexität für jedes Klangereignis einen eigenen Beitrag. Das macht auch Sinn, da wir ja davon ausgingen, dass die Komplexität bei gleichen Tönen eins ist. Ich weiß noch nicht wie ich hier weitermache, aber ich lasse einfach mal eine Formel vom Himmel fallen:

$$\tilde{A_{kl}} = \frac{1}{N} \sum_{i=0}^{N-1} \left( \bra{x_i} A  \ket{x_{i+1}} \right)_{kl},$$

die $i$ sind die Rytmusschritte im kleinsten Zeitintervall.

die $x_i$ sind die Töne im Zeitintervall/ Rythmusschritt $i$

und die $N-1$ Rythmusschritte pro Song.
