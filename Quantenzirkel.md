---
layout: default
title: Kapitel 10
---
# Quantenzirkel
In diesem Teil soll es um die eigentlich bahnbrechende Idee gehen, klassische Daten quantentechnisch auszudrücken. Über die klassischen Daten werde nun also ein hexagonales Grid gelegt, an deren Ecken also Verbundstellen, die Bloch-Kreise liegen. Das sind Qubits, die sich aber auf den reellen Zahlenbereich beschränken o.B.d.A. . Das theoretische Backing muss noch ausgebarbeitet werden. aber es geht im Groben darum, dass die Wege, die klassische Daten durch einen Datenraum ziehen, vorrausgesetzt die Daten lassen sich einer Fouriertransformation unterziehen, modelliert werden können. Mit den Wegen kann dann quantentechnisch weiter gearbeitet werden und alle bekannten Verfahren und Algorithmen können angewendet werden.

Ein Setting könnte wie folgt aussehen:

<img src="blumedlebens.jpg" alt="Anwendung der Blume des Lebens auf den Quantencomputer" style="display: block; margin: 80px auto; max-width: min(100%, 480px); height: auto; transform: rotate(270deg);">
	
Jede Klanquelle hat seine eigene Basis (Eigenbasis)!
	
Es muss einen Weg geben, die Instrumente gemäß ihrem Eigenspektrum zusammemzuführen.

Es zeigte sich auch als sinngemäß in Tönen zu denken und Akkorde erstmal außen vor zu lassen; ein Vektor / eine Superposition, der/die alle Kombinationen aus Klangquelle und Tonfolge enthält! Durch geschicktes Messen bzw. durch einne entsprechenden Quantenschaltkreis 'überleben' gerade die Kombinationen/Superpositionen, die dem Wesen der Musik / des Schaltkreises entsprechen. Möglich wäre es auch einen Automaten zu entwickeln, der Liedern einen Quantenschaltkreis zuordnet, sodass der Vektor / die Superposition aller möglichen Lieder sprich alle Töne und alle Instrumente (Quatenparallelismus) als Ausgangspunkt genommen werden kann. Mit Ausgangspunkt ist der Ausgangs- / bzw- der Inputvektor gemeint und der Schaltkreis wirkt darauf vergleichbar mit einem Projektor, der die physikalisch möglichen Zustände (Quantenschaltkreis = Lied) aus der Überlagerung 'herausfischt'.

Welche Aspekte der Musik sind es, die der Mensch bzw. das Gehör oder das Gehirn als gut oder schlecht bewertet? Was macht Musik eigentlich aus? Wahrscheinlich ein komplexes Zusammenspiel aus musikalischen Bausteinen. Das Ziel der Forschung ist es, dieses komplexe Zusammenwirken der einzelnen Bausteine / Elemente besser zu verstehen. Dafür kommt die Quantenmechanik zum Einsatz. 

Ich verwende nicht einfach das Skalarprodukt, um die Ähnlichkeit zweier Töne zu bestimmen, sondern benutze eine Ähnlichkeitsmatrix, die als Einträge die Ähnlichkeit von Tönen zueinander enthält. Wenn ich dann das Matrixelement $ \bra{\psi_1}A\ket{\psi_2}$ bilde, dann erhalte ich ein Maß dafür, wie ähnlich sich Lieder sind:

$$\frac{1}{\sqrt{2}} (\bra{a'}+\bra{e'}) A \ket{c''} = \bra{a'} A \ket{c''} + \bra{e'} A \ket{c''}.$$

Wenn man in einem Lied viele Töne hat, die gleichzeitig liegen, addieren sich die Wahrscheinlichkeiten und es wird wahrscheinlicher, dass zwei Töne auf einen folgen, als dass ein Ton auf den anderen folgt respektive gewöhnliche und außergewöhnliche Musik. Die Matrix A enthält die Wahrscheinlichkeiten aufeinanderfolgender Töne also Intervalle: Manche Intervalle sind wahrscheinlicher als andere so die Annahme. Eine kleine Septime tritt seltener auf, als eine Quinte oder ein Quartschritt. Die Idee ist es, ich widerhole, in Tönen und nicht in Akkorden zu denken. Das bedeutet, dass der Quantencomputer mit seinem Quantenparallelismus für alle Töne ermitteln soll, welche Wahrscheinlichkeit ein Lied besitzt. Folgen viele ungewöhnliche Akkorde aufeinander, so wird der Sept-Schritt wahrscheinlicher und ein geringerer Wert fließt gemäß der Ähnlichkeitsmatrix in die Gesamtwahrscheinlichkeit eines Lieds ein. Im Zuge dessen, soll das gesamte Spektrum den Intervallen gemäß analysiert werden. Die AUflösung des Quantencomputers dient dabei dazu, möglichst gründlich vorzugehen. Siehe Kapitel 9 : [Musikbearbeitung](Musikbearbeitung.md).

Lieder werden sich im Chorus ähnlicher sein, als im Chorus und der Bridge! 

Um nochmal zu dem eigentlichen Ansatz zurückzukehren: Da ich ja im weiteren Sinne danach trachte, das Genom zu entschlüsseln, suche ich nach (quanten-)informatorischen Wegen, den Algorithmus für die Musik auf das Genom anzuwenden. Und da kommt mir sofort dieses eine Vorgehen in den Sinn, Genau wie bei der Musik geht es im Genom darum, die Lieder also das Genom gegeneinander abzuspulen, um die Strukturen innerhalb des Genoms bzw. des Lieds zu finden, die sich wiederholen. Wobei laut meiner Informatorik jeder Abschnitt eines Liedes bzw. jeder Abschnitt eines Genoms durch eine lineare Abbildung in ein anderes Gewand geworfen werden kann. Das sieht im Klangbild wie folgt aus: Ein Ton wird gespielt und hier ist der Punkt, wo das (quanten-)neuronale Netzwerk zum Tragen kommt. Welches ich noch nicht entworfen habe. Aber die Idee steht schonmal. Es wird im wesentlichen darum gehen die Lieder gemäß Kapitel 6 : [Quantenmusik](Quantenmusik.md) gegeneinander abzuspulen bzw. abzuspielen und in den zufällig gewählten Prozess des Liedervergleichens einen Term einzubauen, der neuronal funktioniert. Bei diesem term handle es sich um eine Matrize. Es werden also die Lieder gegeneinander projiziert, sprich deren Überlappung gemessen. Als Gewicht wird für den ersten Fall immer eine Einheitsmatrix verwendet.

Ich dachte nun, dass es evtl. weniger sinnvoll ist, die Feinstruktur über Matrizen zu definieren bzw. abzuholen, sondern es sei eleganter über die prozentuale Ähnlichkeit zu gehen. Denn es gelte o.B.d.A., dass ein Ton a immer dem a ähnlicher sein wird als sagen wir dem c. Außerdem wird ein gesungener Ton zu einem anderen gesungenen Ton ähnlicher sein, als würde man eine E-Gitarre mit einem Gesang vergleichen. So oder so ähnlich kann dann im letzteren alles abgeholt werden. Und die Musik wird in ihre Einzelteile zerlegt. 
