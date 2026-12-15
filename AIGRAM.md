---
layout: default
title: Kapitel 3
---
# Gram-Matrix

Als erstes wird die Gram-Matrix aufgestellt. In der Quantenmechanik werden seit jeher Betragsquadrate verwendet und zur besseren Veranschaulichung werde ich sie auch hier bei dieser Gram-Matrix verwenden:

$$G = 
	\begin{pmatrix}
	\lvert \braket{a\vert a} \rvert^2 & \lvert \braket{a\vert b} \rvert^2 & . & . & . \\
	\lvert \braket{b\vert a} \rvert^2 & \lvert \braket{b\vert b} \rvert^2 & . & . & . \\
				. 				 &							    & . &   &   \\
				. 				 &    						    &   & . &   \\
				.				 &							    &   &   & . 
	\end{pmatrix}.$$
	
$\lvert \braket{a\vert b} \rvert^2$ ist die Wahrscheinlichkeit ein System, das sich im Zustand $\ket{a}$ befindet, doch noch im Zustand $\ket{b}$ vorzufinden. Man spricht auch von einem Überlapp! Der Zustand $\ket{b}$ hat einen Anteil bzw. einen Überlapp an $\ket{a}$. Es ist also nicht so, dass sich die beiden Zustände $\ket{a}$ und $\ket{b}$ maximal unterscheiden.

<p style="font-size: 1.25em; font-weight: bold;">Pipeline; Effizienz 1 Mrd. songs</p>


active learning siamesisches neuronales Netzwerk

$$\braket{x \vert y} = [0,1]$$

Gram-Matrix : 

$$G = 
\begin{pmatrix}
	\braket{x\vert x} & \braket{x\vert y} & . & . & . \\
	\braket{y\vert x} & \braket{y\vert y} & . & . & . \\
	. 				 &							    & . &   &   \\
	. 				 &    						    &   & . &   \\
	.				 &							    &   &   & . 
\end{pmatrix}.$$

$$G=\frac{1}{N}xx^T$$

$$v_j=\frac{1}{\lambda_j N}x^T u_j$$

$$G\ket{u_j} = \lambda_j \ket{u_j}\text{; } C \ket{v_j} = \lambda_j \ket{v_j}$$

Kovarianzmatrix: $$C=\frac{1}{N}x^Tx$$

$$u_j=\frac{1}{\lambda_j N}x v_j$$

$x$ : Datensatz
