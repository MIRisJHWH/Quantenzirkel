---
layout: default
---

[← Zurück zur Startseite](index.md)
maximize $$\det (P-Q) \rightarrow$$ verschiedenartig

minimize $$\det (P-Q) \rightarrow$$ ähnlich


Die Matrizen P bzw. Q sind die Lieder, die durch folgende Darstellung defniniert bzw. beschrieben werden:

$$
P= \frac{1}{N}\sum_{i=0}^{N-1} \ket{x_n} \bra{x_{n+1}} \text{.}
$$

Oder auch Q:

$$
Q=\frac{1}{N}\sum_{i=0}^{N-1} \ket{x_n} \bra{x_{n+1}} \text{.}
$$

Es sei hier anzunehmen, dass diese Darstellung (editierte Projektordarstellung, erweiterte Dichtematrizendarstellung) bestehend aus einem/r konstruierten Projektor/Matrix aus einem slice $\ket{x_n}$ mit einem slice $\bra{x_{n+1}}$ überlgen ist, da hiermit deutlich mehr Information 'aufgespannt' werde, als seien einfach nur die Vektoren $\ket{x_n}$, bzw. deren eigentlicher Projektor bzw. deren eigentliche Dichtematrix $\ket{x_n}\bra{x_n}$ verwendet worden.




Wobei gelte. dass

$$S^{(i)} \ket{a_n^{(i)}}=\ket{x_n}.$$

Die  $S^{(i)}$ stellen dabei die Instrumente $(i)$ respektive die spektrale Verteilung jener dar. Die $\ket{x_n}$ sind die Momentaufnahmen, das meint, die Lieder werden in kleine 'Fourier'-Häppchen unterteilt und die Ket-Vektoren erhalten für Momentaufnahme bspw. $n=100$ die entsprechenden Einträge für den Pegel Schnitt $n=100$. Wenn die Datei in $10^6$ slices unterteilt wird läuft $n$ bis $10^6$. Die Dimensionalität der Vektoren bestimmt die Auflösungen der Frequenzen, wobei jede Dimension für eine charakteristische Frequenz steht. Folgendes:

$$\sum_i^{\text{Instrumente}} S^{(i)} \ket{a^{(i)}},$$

steht für die Kodierung des eigentlichen Signals bzw. Liedes $P$ und $Q$. Über die $\ket{a^{(i)}}$ werden die Instrumente sequentiell gelegt, das meint, dass die $\ket{a^{(i)}}$ zwar eine Momentaufnahme (Fourier-slice) meinen, dass aber erst durch die Sequenz respektive das Instrument $S^{(i)}$, welche/s über den Code $\ket{a^{(i)}}$ gelegt wird, das eigentliche Spektrum $\ket{x_n}$ entsteht.

Die $\ket{a^{(i)}}$ werden 1-0-kodiert, das meint, dass sie im eigentlichen über Theta-Funktionen beschrieben sind und die Ket-Vektoren lediglich beschreiben, ob ein Ton an bzw. aus ist, ob eine Saite, Luftsäule etc. schwingt oder still seht. Denn es verhält sich ja bekanntlich wie folgt. Wenn ein Instrument das a einfach gestrichen spielt, schwingen auch immer alle anderen Töne mit. Jedoch unterscheidet sich das Spektrum des Tons einer Blockflöte entscheidend von dem eines Klaviers. Die $S^{(i)}$ sind daher Matrizen, die für jeden gespielten Ton, der einem Vektor entspricht - 2 Töne gleichzeitig auf einem Instrument sind dann eben halt ein Vektor mit 2 Einträgen ungleich 0 etc. pp. - ein ganzen Spektrum abbilden. Das heißt in der Praxis, dass die $\ket{a^{(i)}}$ Peaks bei den Tönen der scale des Musikstücks enthalten respektive die Patitur, das sind die Noten, die überhautp gespielt werden. 
	
	
	 
	
	 
