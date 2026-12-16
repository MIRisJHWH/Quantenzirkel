---
layout: default
title: Kapitel 9
---
# Musikbearbeitung
Das Programm soll auch in der Lage sein, mittels Foutier-Transformation zu erlernen, wie ein Instrumnet 'klingt'. Wenn der Agent also das Spektrum eines Liedes hat, dann kann er es analysieren und sagen, welche musikalischen Komponenten auf dem Track zu hören sind. Das kann er indem er eine Extremalwertaufgabe löst, nach der das Spektrum so mit Instrumenten aufgefüllt wird, dass der Überlapp von Lied und erlernten Instrumenten maximal wird. 
Ich dachte auch dabei daran, das Feld respektive das Spektrum zu kodieren und quantenmechanisch zu erfassen. Es geht darum Block-Kugeln bzw. Bloch-Kreise, die ein Qubit im Komplexen bzw. im Reelen beschreiben zu verwenden, um die klassischen Daten zu erfassen. Dafür wird ein hexagonales grid über die Daten gelegt und die klassischen Pegelwerte entsprechen dann einem quantenmechanischen Weg und nicht mehr nur einem Vektor. Das war auch der entscheidende Ansatz, der mir einst kam. Mit einem Quantencomputer Wege, wie wir sie aus der Quantenfeldtheorie kennen, zu berechnen. Wenn es also möglich sei, quantenfeldtheoretische Wege mittels Quantencomputing zu evaluieren, dann stünden neue ungeahnte Wege offen, siehe Kapitel 10 : [Quantenzirkel](Quantenzirkel.md).

In diesem Beispiel wäre der Weg, den die klassischen Daten im zweidimensionalen (Fourierspektrum) bilden, eindeutig und führt dazu, allgemeinhin fouriertransforrmative Daten, also alle Daten, die sich fouriertransformieren lassen, quantentechnisch zu erfassen. Im nächsten Schritt geht es dann darum, Berechnungen wie ein neuronales Netzwerk auf die Daten anzuwenden.

Auf einem anderen Blatt steht geschrieben, dass es zur Musikbearbeitung zielführend ist, wenn das Fourierslice als Wellenvektor 

$$\ket{\psi_i} = \sum^{N-1}_j a_j \ket{j}$$

dargestellt wird. In dieser Formel sind die Einträge des Wellenvektors $$\ket{\psi_i}$$ gerade die Pegel des klassischen Fouriersignals bzw. eines Schnitts $i$. Über die $j$ wird summiert, sodass die Basisvektoren $$\ket{0}, \ket{1}, \ket{2}, \ket{3}, ...$$ die Auflösung des Signals bestimmen. Ist die Frequenz also in 1000 Werte unterteilt, läuft $j$ bis 999.

Jetzt geht es weiter; die Lösung des Algorithmus bzw. der Maschine wird durch ein lineares Gleichungssystem dargestellt.

$$M \begin{pmatrix} \ket{\text{Gitarre}} \\ \ket{\text{Gesang}} \\ \ket{\text{Trompete}} \\ . \\ . \\ . \end{pmatrix} = \begin{pmatrix} \ket{\psi_1} \\ \ket{\psi_2} \\ \ket{\psi_3} \\ . \\ . \\ . \end{pmatrix},$$

wobei die Slicedicke respektive die Größe des maximalen Parameters $i_{max}$, für $i$ siehe oben, bestimmt wie das Programm die Matrixelemente von $M$ bestimmt. Es muss sich also um einen Quantenparallelismus handeln: Zuerst berechnet der Quantencomputer alle Möglichkeiten der Instrumentalbelegung maximaler Slicedicke also $i_{max}=1$ - ein Slice. Der Quantencomputer erhält daraufhin maximal viele Lösungen des Gleichungssystems, welches dann wie folgt ausieht:

$$m_{11} \ket{\text{Gitarre}} + m_{12} \ket{\text{Gesang}} + m_{13} \ket{\text{Trompete}} + ... = \ket{\psi_1}$$

Die $m_{ij}$ bestimmen hierbei die Anzahl der Wiederholungen eines Instrumentalteils, z.B. in dem Song kommt 100 mal das c ein gestirchen auf der Gitarre vor. Dann wäre für die Slicedicke 1 $m_{11}=100$. Damit das so funktionieren kann, muss es eine Datenbank geben, die groß genug ist und alles enthält. Vom leisesten Ton bis zum kompliziertesten Riff.

Doch halt! Es naht Rettung. 

Wenn es doch möglich wäre, fertig aufgenommene Lieder als Grundbasis für die, wie ich es hier nenne 'Samples', zu verwenden. Ein 'Sample' wäre z.B. $\ket{\text{Gitarre}}$. Es handelt sich also auch hier um einen lernenden Algorithmus, der in irgendeiner Form Lieder zerstückelt und die einzelnen Parts in vielfältiger Auflösung respektive Slicedicke abspeichert. Der Algortihmus muss außerdem unterscheiden können, wie er im einzelnen die 'Samples' zusammenführt. Denn er kann ja nicht den Gitarrenpart beliebig klein zerstückeln und dann einen Teil von Trompete zusammenmischen, um dann Bassdrum zu erhalten.

Man kann es auch wie folgt angehen:
Wenn wir von einzelnen Tönen, über samples bis hin zu ganzen Liedern gehen, es hierarchisch aufbauen. Denn es gilt, dass die Lieder aus samples zusammengesetzt sind und samples wiederum aus Tönen. Es gibt große 'sampling'-Datenbanken, die verwendet werden könnten. Lieder gibt es ohnehin zu Hauf. Im ersten Prozessschhritt erkenne der Computer die Matrixelemente $M$;
$N$;
$L$:

$$\ket{\psi_i} = \sum_k M_{ik} \ket{\text{rohling}_k}\text{, Töne supervised}$$

$$\ket{\chi_i} = \sum_k N_{ik} \ket{\psi_k}\text{, samples supervised}$$

$$\ket{\xi_i} = \sum_k L_{ik} \ket{\chi_k}\text{, Lieder supervised}.$$

Links stehen die zusammengesetzten Spektren und die Ket-Vektoren rechts sind die Bausteine auf denen alles aufbaut. Man kann es sich so vorstellen, dass im ersten Schritt Samples aus Rohlingen gebaut werden. Rohlinge sind in diesem Fall einzelne Töne. Es wird dabei ein anderes Verfahren als oben angewendet, wobei dem gemäß auch ein lineares Gleichungssystem aufgestellt wird, das zunächst bezüglich der 
$\ket{\text{rohling}\_{k}}$
gelöst werde. Ein Trainer verfolgt die Prozedur und entscheidet, ob der Algorithmus die rohen Töne richtig dem sample zugeordnet hat. Die Matrixelemente können so gesehen als Modifizierung gesehen werden; wie kann der unverzerrte Ton einer E-Gitarre modifiziert werden, sodass ein sample entsteht. Das löst genau das Problem von oben mit der Gitarre, der Trompete und der Bassdrum, die durch den Algorithmus 
beliebig zusammengesetzt bzw. zusammengewürfelt werden könnten. Wir besitzen z.B. einen Ton 
$\ket{\text{rohling}\_{k}}$
, der eingespielt wurde bspw. im Sinne des MIR Music Information Retrieval; es werden Matrixelemente gesucht, die aus dem Rohling ein sample erzeugen. Es kann nur mit Modifizierung funktionieren, weil es bei weitem nicht so viele samples wie Lieder gibt bzw. so viele Ton-Rohlinge wie samples. Die gefundenen Matrixelemente $M$, $N$, $L$ beschreiben dann im wesentlichen die Normierung des Signals bzw. dessen Lautstärke und wie ich es nenne, deren Einfluss! Fließt das c ein gestrichen auf der Gitarre ein mal oder zwei mal oder drei mal in das sample ein, wird durch die $M_{ik}$ definiert. Außerdem deren Lautstärke. Zusammengefasst als Normierung oder besser gesagt Einfluss; eine Kombination aus Lautstärke und Anzahl. Genau so verhält es sich mit den Liedern, die aus samples aufgebaut werden. Bereits bestehende Datenbanken dienen hierbei als Fundament und es soll dann im weiteren auch darum gehen, dass der Algorithmus weitere Rohlinge und samples aus den Liedern erkennt. Die Datenbanken dienen hierbei als Trainingsmaterial für den Algorithmus. Sprich, wenn der Algorithmus es schafft, samples korrekt den Liedern zuzuschreiben und Rohlinge korrekt den samples, dann wird er es auch schaffen das gleiche auf unbekanntes Datenmaterial anzuwenden, in weiterem Sinne. Denn es ist noch nicht klar, wie der Algorithmus den Sprung schafft vom Training ins echte Leben. Ich denke nur, dass der Algorithmus die Ton-Rohlinge irgendwie fürs Training verwendet. So viel dazu- Desweiteren gilt; wenn man die Definitionen der Töne in die samples und weiter in die Lieder einsetzt:

$$\ket{\xi_i}=\sum_{k,l,m} L_{ik}N_{kl}M_{lm} \ket{\text{rohling}_m}.$$

Die Idee wäre es jetzt außerdem, die Ton-Rohlinge durch Matrizen zu modulieren, zu modifizieren und zu modellieren. Dafür wird ganz einfach genauso wie in Kapitel 2 : [Determinant-Quotientensatz](determinante.md) ein Ton definiert, der allein von der Patitur abhänge: 

$$
S \ket{a_0^{\text{Geige}}} = S  \begin{pmatrix} 1 \\ 0 \\ 1 \\ 1 \\ 0 \\ 1 \end{pmatrix} = \begin{pmatrix} s_{11} + s_{13} + s_{14} + s_{16} \\ s_{21} + s_{23} + s_{24} + s_{26} \\ s_{31} + s_{33} + s_{34} + s_{36} \\ . \\ . \\ . \end{pmatrix}.
$$

Das bedeutet nur zur Wiederholung, dass die Matrize S die komplette Information über den Sound im eigentlichen enthält. Die erste Zeile von $S$ beschreibt die Auswirkung der ersten Saite, wenn man denn so will, auf das gesamte Spektrum: Wo im Notenvektor eine 1 steht, steht dann in jeder Zeile des resultieren Vektors (links) ein Beitrag der Matrize S, und zwar gerade der ersten Zeile nämlich, Die zweite Zeile von $S$ beschreibt viel mehr, wie sich die zweite Saite, wenn man denn so will einer Gitarre, auf das gesamte Spektrum auswirkt. In dieser Näherung tragen die Beiträge derSaiten linear zum gesamten Sound bei: sechs mal die e-Saite angeschlagen sei dasselbe wie auf einer Gitarre alle Saiten anzuschlagen, vorrausgesetzt es sind nur e-Saiten auf der Gitarre gespannt.
Außerdem kommt es zu Interferenzen! Aber dazu später mehr. Machen wir bei der Formel oben weiter: Es gelte dann für $\ket{\xi_i}$:

$$\ket{\xi_i}=\sum_{k,l,m} L_{ik}N_{kl}M_{lm} S^{(j)} \ket{a_m^{(j)}}.$$

Vorrausgesetzt wird jedoch, dass die $\ket{a_m^{(i)}}$ auch tatsächlich einzelne Töne bzw. die kleinste sinnvolle Tonabfolge repräsentieren. Es gibt zum Beispiel Hall-Effekte, die sich langsam nur aufbauen oder man denke an ein Delay. Denn die Matrtize $S^{(i)}$ soll ja den Ton bzw. die kleinste sinnvolle Tonabfolge in ein sinnvolles Spektrum verwandeln, das in anderen weiteren Liedern wieder zu finden sein soll, rein informatorisch. Zum Beispiel klingt eine Gitarre von Gibson anders als eine Gitarre von Fender. Und so steht das $S^{(1)}$ für die Gibson Gitarre und das $S^{(2)}$ für die Fender Gitarre. So erhält jedes denkbare musikalische Element eine Matrize, die beschreibt, wie sich das Spektrum beim Anschlag bzw. Bedienen des Instruments aufbaut. Die $\ket{a_m^{(j)}}$ sind ja respektive die Patitur. Das $(j)$ beschreibt das musikalische Element respektive das Instrument bzw. die Klangquelle und das $m$ beschreibt im weiteren Sinne die Abfolge. Es sind mit dem $m$ gerade die Slices also die Schnitte gemeint. Es gelte außerdem und überhaupt: Fügen wir die Fourier-Slices/-Schnitte nacheinander zusammen, erhalten wir ebenfalls ein Fourierslice mit einer dickeren Slicedicke respektive einer größeren Zeitspanne. Darin könnte auch der Schlüssel für das Funktionieren des gesamten Vorgehens liegen. Denn darin liege der Quantenvorteil respektive -parallellismus verborgen.

Es muss also möglich sein, dem (Quanten-)Computer eine if-Abfrage aufzuzwängen: Wenn (if) das Fourierslice x in anderen Liedern vorkommt, kommt das Fourier-Slice x+1 (bzw. x-1) auch darin vor?
Wenn ja: Füge die slices zusammen und merke dir das Ergebnis. Prüfe von nun an das zusammengefügte Fourier-Slice auf Übereinstimmung mit anderen Liedern.
Wenn nein: Das Fourier-Slice ist zu komplex, der musikalische Abschnitt ist zu lang bzw. es kommt so nur einmal vor. Merke dir das Slice und prüfe mit diesem nun andere Lieder. Es ist vollkommen.
Die Idee ist es nun, die gesamte hier beschriebene Mathematik bzw. besser Informatik in Übereinstimmung mit der Datenbank zu bringen. Eine enorme Anzahl von Fourier-Slices aus allen Liedern und mit hoher Auflösung wird in Superposition gebracht und nacheinander auf die Daten projiziert. Und dabei wird halt der obige Algorithmus angewendet. So weit bin ich noch nicht!

Um das noch zu präzisieren:
Es ließe sich ein Zustand präparieren, der die Slices als Superposition darstellte:

Superposition

$$\sum_{i=1}^N \ket{\xi_i}=\sum_{i=1}^N \sum_{k=0}^{M-1} a_k^{(i)} \ket{ki}.$$

Dabei sind die Ket-Vektoren $\ket{i}$ dafür zuständig die Abtastung entsprechend zu steuern. 
Man hat dann für $\ket{i}$ eine zeitliche Komponente und der Gedanke ist es, alle Signale addieren zu können.

Was in der folgenden Darstellung gipfelt; alle daten sind diskretisiert und es gilt nur, ist die Koordinate innerhalb trägt sie zur Superposition bei, ist sie außerhalb nicht - gleich 0.

<img src="sounddiscretization.svg" alt="Sound Discretization" style="width: 500px; height: auto; transform: rotate(90deg); margin: 50px auto; display: block;">

$$\ket{\psi} = \sum_{ijk} C_{ijk} \ket{ijk}\text{ mit } C_{ijk} \in \{0,1\}$$

Aber was bedeutet es, wenn jetzt alle Achsen diskretisiert werden? Man kann sich die aneinander gehängten Fourier-Spektren wie einen Schlauch vorstellen, wobei das $\ket{ijk}$ lediglich dafür zuständig ist, die Zustände in Superposition bringen zu können. Der Weg ist es, die klassischen Daten erst einmal in Quantendaten umzuwandeln, sprich aus den klassischen Werte-Tripeln (Frequenz, Amplitude, Zeit) einen Vektor zu generieren, der alle Werte-Tripel eines Songs enthält und zwar als Superposition. Somit wird das Superpositionsprinzip der Quantenmechanik perfekt ausgenutzt. Es gelte dann wieder wie oben, o.B.d.A. :

$$\ket{\text{Trompete}} = \sum_{ijk} C^{\text{Trompete}}_{ijk} \ket{ijk},$$

$$\ket{\text{Triangle}} = \sum_{ijk} C^{\text{Triangle}}_{ijk} \ket{ijk},$$

$$M \begin{pmatrix} \ket{\text{Trompete}} \\ \ket{\text{Triangle}} \\ . \\ . \\ . \end{pmatrix} = M \begin{pmatrix} \sum_{ijk} C^{\text{Trompete}}_{ijk} \ket{ijk} \\ \sum_{ijk} C^{\text{Triangle}}_{ijk} \ket{ijk} \\ . \\ . \\ . \end{pmatrix} = \begin{pmatrix} \ket{\psi_1} \\ \ket{\psi_2}  \\ . \\ . \\ . \end{pmatrix}.$$

Zur Veranschaulichung für die erste Zeile gelte:

$$m_{11} \sum_{ijk} C^{\text{Trompete}}_{ijk} \ket{ijk} + m_{12} \sum_{ijk} C^{\text{Triangle}}_{ijk} \ket{ijk} +  ... = \ket{\psi_1}.$$

Fraglich ist nachwievor wie der (Quanten-)Computer spürt, an welcher Stelle des Songs er die $\ket{\text{Trompete}}$ etc. setzen soll. 

Es müsste eine Art Schleife mit if-Abfrage geführt werden - wieder im Quantenparallelismus wie oben beschrieben. Die $\ket{\text{Trompete}}$ etc. ist ja erstmal fest gesetzt, das meint, die $C_{ijk}$ navigieren so, als ob jedes 'Sample' bzw. jeder Ton-Rohling für sich genommen stünde. Jedes 'Sample' und jeder Ton-Rohling beginnen bei $C_{000} \ket{000}$ und erhalten dann einen Eintrag ungleich 0 für ein Ensemble $(i,j,k) (k=0)$. Einfach weil die Aufnahme bei $(k=0)$ beginnt. Innerhalb eines Lieds liegt das Tonmaterial jedoch keineswegs am Anfang. Das eine Lick beginnt später als der erste Ton und manche Akkorde erscheinen erst am Ende. Das bedeutet $\ket{ij}$ sind statisch zu betrachten, denn die Skala (Frequenz, Amplitude) ist immer dieselbe und ist für jedes Tonmaterial gleich auszurichten. Werden zwei Fourier-Slices addiert und ein Quant trifft auf das andere (der index k wird herausgeschoben): 

$$\ket{12}+\ket{12} = 2 \ket{12},$$

Sieht man, dass es so keinen Sinn ergibt!!!

Jedoch ließe sich evtl. mit Projektoren arbeiten (ohne k jetzt):

$$\Rightarrow \ket{\psi} = \sum_{ij} C_{ij} \ket{ij},$$

$$\ket{\text{sample 1}} = \sum_{ij} A_{ij} \ket{ij},$$

$$\ket{\text{sample 1}}\braket{\text{sample 1}\vert \psi} = \sum_{ijkl} A_{ij} C_{kl} \braket{ij \vert kl}(\sum_{ij} A_{ij} \ket{ij}) = \sum_{(i,j)=(k,l)} A_{ij} \ket{ij} = \sum_{(i,j)=(k,l)} C_{ij} \ket{ij}.$$

Das Ergebnis der Projektion $\ket{\text{sample 1}}\braket{\text{sample 1}\vert \psi}$ ist also gerade der Überlapp der Spektorgramme $(\text{sample 1}, \psi)$ und ergibt wieder ein Spektorgramm im Sinne der obigen Grafik. Damit ließe sich evtl. arbeiten, denn der Überlapp lässt sich wieder mit den ursprünglichen Spektogrammen vergleichen:

$$Y=\braket{\psi \vert \text{sample 1}}\braket{\text{sample 1}\vert \psi},$$

wie viel Anteil hat der Überlapp am Lied. Dieser Wert $Y$ kann entlang der Zeitachse $\ket{k}$ maximiert werden, wodurch erzielt wird, dass im Falle, dass er 1 wird (inklusivierend eines Normierungsfaktors) das sample 1 tatsächlich im Lied $\psi$ zu finden ist.


<p style="font-size: 1.25em; font-weight: bold;">Hier weitere Berechnungen anfügen</p>

Für die allgemeine Betrachtung (architektonisch) gelte meine Hypothese:
Das Modell soll gegen 3 Werte streben:

-wenige Klangquellen

-maximale Überlappung

-maximale Euphonie

Führt über eine Extremalwertaufgabe + Cost-function

zum DEEP LEARNING

Abstrahiert bzw. konzeptionell bedeutet das für das Quantencomputing:
Der Operator bzw. der Schaltkreis ist die Messgröße!!! In meinem Fall das Instrument also die Klangquelle. Außerdem bedeuten die Eigenwerte des Schaltkreises/Operators die Messwerte sprich Klavier, Gesang, etc. pp. und die Eigenvektoren die jeweiligen Spuren. Der Input ist das Lied. Also: Man weiß sofort, welches Instrument vorkommt und die eigentliche sounddatei (Spektogramm) liegt im Phasenraum als Punkt vor. Das wiederum bedeutet, der Raum, der durch die Messgröße/den Schaltkreis vollständig beschrieben werden muss (v.S.k.O.), gibt den sound vollständig wieder! Denn die Basis ist eine vollständige Basis zur Heranziehung der Beschreibung aller Musikalien der Datenbank. Die verschiedenen Aspekte, Basis, Raum, Observable, Eigenvektoren, Eigenwerte, Instrumente, Klangquellen, Spektrogramme hängen also in komplexer Art und Weise miteinander zusammen. 
