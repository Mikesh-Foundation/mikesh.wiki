For energy group i (where i > 1 and i< N) the linear interpolation is given by following eqations

$$a_{i-1}^{2/2} \cdot E_{i-1}^{UP} + b_{i-1}^{2/2} = a_{i}^{1/2} \cdot E_{i}^{DW} + b_{i}^{1/2}$$

$$\frac{{E_{i}^{IN}}^{2} - {E_{i}^{DW}}^{2}}{2} \cdot a_{i}^{1/2} + (E_{i}^{IN} - E_{i}^{DW}) \cdot b_{i}^{1/2} + \frac{{E_i^{UP}}^2 - {E_i^{IN}}^{2}}{2} \cdot a_i^{2/2} + (E_i^{UP} - E_i^{IN}) \cdot b_i^{2/2} = \Phi_i \cdot (E_i^{UP} - E_i^{DW})$$

$$a_{i}^{1/2} \cdot E_{i}^{IN} + b_{i}^{1/2} = a_{i}^{2/2} \cdot E_{i}^{IN} + b_{i}^{2/2}$$

If $(\Phi_i \geq \Phi_{i-1} \land \Phi_i \leq \Phi_{i+1}) \lor (\Phi_i \leq \Phi_{i-1} \land \Phi_i \geq \Phi_{i+1}):$

$$a_i^{1/2} = a_i^{2/2}$$

else:

$$a_i^{1/2} = -a_i^{2/2}$$

For i = 1 and i = N the first condition is used automaticaly.


System of equations for group i (where i > 1 and i< N) which is neither local maximum or minimum can be written as following matrix, for unknowns $a_{i-1}^{2/2}, b_{i-1}^{2/2}, a_{i}^{1/2} , b_{i}^{1/2}, a_{i}^{2/2} , b_{i}^{2/2}$:

$$
\left(\begin{array}{cccccc|c}
E_{i-1}^{UP} & 1 & -E_{i}^{DW} & -1 & 0 & 0 & 0 \\
0 & 0 & \frac{{E_{i}^{IN}}^{2} - {E_{i}^{DW}}^{2}}{2} & (E_{i}^{IN} - E_{i}^{DW}) & \frac{{E_i^{UP}}^2 - {E_i^{IN}}^{2}}{2} & (E_i^{UP} - E_i^{IN}) & \Phi_i \cdot (E_i^{UP} - E_i^{DW}) \\
0 & 0 & E_{i}^{IN} & 1 & -E_{i}^{IN} & -1 & 0 \\
0 & 0 & 1 & 0 & -1 & 0 & 0 \\
\end{array}\right)
$$

Entire system of equations for all variables can be therefore written as following matrix:

$$
\left(\begin{array}{cccccccccc|c}
E_{i-2}^{UP} & 1 & -E_{i-1}^{DW} & -1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & \frac{1}{2}\cdot(E_{i-1}^{IN}}^{2} - {E_{i-1}^{DW}}^{2}) & (E_{i-1}^{IN} - E_{i-1}^{DW}) & \frac{1}{2}\cdot({E_{i-1}^{UP}}^2 - {E_{i-1}^{IN}}^{2}) & (E_{i-1}^{UP} - E_{i-1}^{IN}) & 0 & 0 & 0 & 0 & \Phi_{i-1} \cdot (E_{i-1}^{UP} - E_{i-1}^{DW}) \\
0 & 0 & E_{i}^{IN} & 1 & -E_{i}^{IN} & -1 & 0 & 0 & 0 & 0 & 0  \\
0 & 0 & 1 & 0 & -1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & E_{i-1}^{UP} & 1 & -E_{i}^{DW} & -1 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & \frac{1}{2}\cdot({E_{i}^{IN}}^{2} - {E_{i}^{DW}}^{2}) & (E_{i}^{IN} - E_{i}^{DW}) & \frac{1}{2}\cdot({E_i^{UP}}^2 - {E_i^{IN}}^{2}) & (E_i^{UP} - E_i^{IN}) & 0 & 0 & \Phi_i \cdot (E_i^{UP} - E_i^{DW}) \\
0 & 0 & 0 & 0 & E_{i}^{IN} & 1 & -E_{i}^{IN} & -1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 & -1 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & E_{i}^{UP} & 1 & -E_{i+1}^{DW} & -1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & \frac{1}{2}\cdot({E_{i}^{IN}}^{2} - {E_{i}^{DW}}^{2}) & (E_{i}^{IN} - E_{i}^{DW}) & \frac{1}{2}\cdot({E_i^{UP}}^2 - {E_i^{IN}}^{2}) & (E_i^{UP} - E_i^{IN}) & \Phi_{i+1} \cdot (E_i^{UP} - E_i^{DW}) \\
0 & 0 & 0 & 0 & 0 & 0 & E_{i+1}^{IN} & 1 & -E_{i+1}^{IN} & -1 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & -1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & E_{i-1}^{UP} & 1 & -E_{i}^{DW} & -1 & 0 \\
\end{array}\right)
$$