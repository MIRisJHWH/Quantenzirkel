---
layout: default
---

[← Zurück zur Startseite](index.md)

Großes $$\det(\left|{P-Q}\right|) \rightarrow$$ verschiedenartig,

Kleines $$\det(\left|{P-Q}\right|) \rightarrow$$ ähnlich.


Die Matrizen P bzw. Q sind die Lieder, die durch folgende Darstellung defniniert bzw. beschrieben werden:

$$
P= \frac{1}{N}\sum_{i=0}^{N-1} \ket{x_n} \bra{x_{n+1}} \text{.}
$$

Oder auch Q:

$$
Q=\frac{1}{N}\sum_{i=0}^{N-1} \ket{x_n} \bra{x_{n+1}} \text{.}
$$

Es sei hier anzunehmen, dass diese Darstellung (editierte Projektordarstellung, erweiterte Dichtematrizendarstellung) bestehend aus einem/r konstruierten Projektor/Matrix aus einem slice $\ket{x_n}$ mit einem slice $\bra{x_{n+1}}$ überlegen ist, da hiermit deutlich mehr Information 'aufgespannt' werde, als seien einfach nur die Vektoren $\ket{x_n}$, bzw. deren eigentlicher Projektor bzw. deren eigentliche Dichtematrix $\ket{x_n}\bra{x_n}$ verwendet worden.

Das funktioniert nur mit Übergängen: Sonst würden sich die ähnlichen slices einfach statistisch wegheben und der gesamte Ausdruck  $\det(\left|{P-Q}\right|)$  wäre nicht mehr konsistent maximal/minimal. Wenn jedoch Übergänge $\ket{x_n}\bra{x_{n+1}}$ verwendet werden, erhält jeder Beitrag zur Matrix $P$ bzw. $Q$ einen einzigartigen Term. Das heißt, die slicedicke/die Sliceanzahl muss entsprechend gewählt werden: Sie darf weder zu dick noch zu dünn sein. Wählt man sie zu dick verschwindet die Dynamik - es kommen zum Beispiel der Ton a und h nacheinander vor und der Algorithmus erkennt nur a und h als einzelnen Anschlag, die Slicedicke war zu groß. Wenn aber die Slicedicke zu klein gewählt wird, dann verfällt der Effekt des äußeren Produkts, dass die Beiträge zur Matrix $Q$ bzw. $P$ einzigartig sein sollen. In einem Musikstück passiert nicht immer beliebig viel. Wenn man beliebig weit hineinzoomt, erkennt man bald keine Unterschiede mehr. Nur wenn die Slicedicke so gewählt wird, dass von jedem n nach n+1 etwas passiert, kann davon ausgegangen werden, dass die Übergänge (äußeres Produkt) einzigartig sind und dass in die Matrix $P$ bzw. $Q$ ein Beitrag einfällt, der die Struktur des Lieds wiedergibt (Annahme).





Wobei gelte. dass

$$S^{(i)} \ket{a_n^{(i)}}=\ket{x_n}.$$

Die  $S^{(i)}$ stellen dabei die Instrumente $(i)$ respektive die spektrale Verteilung jener dar. Die $\ket{x_n}$ sind die Momentaufnahmen, das meint, die Lieder werden in kleine 'Fourier'-Häppchen unterteilt und die Ket-Vektoren erhalten für Momentaufnahme bspw. $n=100$ die entsprechenden Einträge für den Pegel Schnitt $n=100$. Wenn die Datei in $10^6$ slices unterteilt wird läuft $n$ bis $10^6$. Die Dimensionalität der Vektoren bestimmt die Auflösungen der Frequenzen, wobei jede Dimension für eine charakteristische Frequenz steht. Folgendes:

$$\sum_i^{\text{Instrumente}} S^{(i)} \ket{a^{(i)}},$$

steht für die Kodierung des eigentlichen Signals bzw. Liedes $P$ und $Q$. Über die $\ket{a^{(i)}}$ werden die Instrumente sequentiell gelegt, das meint, dass die $\ket{a^{(i)}}$ zwar eine Momentaufnahme (Fourier-slice) meinen, dass aber erst durch die Sequenz respektive das Instrument $S^{(i)}$, welche/s über den Code $\ket{a^{(i)}}$ gelegt wird, das eigentliche Spektrum $\ket{x_n}$ entsteht.

Die $\ket{a^{(i)}}$ werden 1-0-kodiert, das meint, dass sie im eigentlichen über Theta-Funktionen beschrieben sind und die Ket-Vektoren lediglich beschreiben, ob ein Ton an bzw. aus ist, ob eine Saite, Luftsäule etc. schwingt oder still seht. Denn es verhält sich ja bekanntlich wie folgt. Wenn ein Instrument das a einfach gestrichen spielt, schwingen auch immer alle anderen Töne mit. Jedoch unterscheidet sich das Spektrum des Tons einer Blockflöte entscheidend von dem eines Klaviers. Die $S^{(i)}$ sind daher Matrizen, die für jeden gespielten Ton, der einem Vektor entspricht - 2 Töne gleichzeitig auf einem Instrument sind dann eben halt ein Vektor mit 2 Einträgen ungleich 0 etc. pp. - ein ganzen Spektrum abbilden. Das heißt in der Praxis, dass die $\ket{a^{(i)}}$ Peaks bei den Tönen der scale des Musikstücks enthalten respektive die Patitur, das sind die Noten, die überhaut gespielt werden. Theta Funktionen eben, über die gesamte Länge des Lieds, wobei die Funktion $\ket{a(t)}$ genau beschreibt, welche Töne wann klingen.
Die Summe der 
$$\sum_i^{\text{Instrumente}} S^{(i)} \ket{a^{(i)}}$$
bedeutet hiermit also, dass jedes Instrument erstmal das gesamte Spektrum bedient und dass ledliglich die definierten Peaks in den $\ket{a^{(i)}}$ definieren, wie das eigentliche Spektrum zum Zeitpunkt $n$ aussieht. Es gibr also für jeden Zeitpunkt bzw. jedes slice n  eine eigene Kodierung für die Patitur also welche Noten werden zu diesem Zeitpunkt gespielt. Die Instrumente und die Kodierung $S^{(i)}\ket{a^{(i)}}$ bzw. die Summe über alle Instrumente, es wird immer über alle Insturmente summiert, da die $\ket{a^{(i)}}$ definieren, welche Instrumente überhaupt 'aktiv' sind, gilt, da die $\ket{a^{(i)}}$ das gesamte Frequennzband charakterisieren, als die $\ket{a^{(i)}}$ zwar nur die Peaks enthalten, aber von ihrer Dimensionalität direkt den $\ket{x_n}$, also dem Spektrum entsprechen. Wobei es eignetlich genau genommen so ist, dass die $\ket{a^{(i)}}$ für jedes Instrument einzeln definiert werden müssen. Und dass ledliglch aus der Summe der einzelnen Noten, sprich Geige, Cello, Kontrabass wtc. für ein Orchester das gesamte Spektrum entsteht. Und die Summe dieser Instrumenten-Spuren-Slices, also das slice aus der Summe verschiedener Instrumentenspuren kann definiert werden. 
	
	
	 
	
	 
