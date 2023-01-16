For energy group i (where i > 1) the linear interpolation is given by following eqations

$$a_{i-1}^{2/2} \cdot E_{i-1}^{UP} + b_{i-1}^{2/2} = a_{i}^{1/2} \cdot E_{i}^{DW} + b_{i}^{1/2}$$

$$\frac{{E_{i}^{MD}}^{2} - {E_{i}^{DW}}^{2}}{2} \cdot a_{i}^{1/2} + (E_{i}^{MD} - E_{i}^{DW}) \cdot b_{i}^{1/2} + \frac{{E_i^{UP}}^2 - {E_i^{MD}}^{2}}{2} \cdot a_i^{2/2} + (E_i^{UP} - E_i^{MD}) \cdot b_i^{2/2} = \Phi_i \cdot (E_i^{UP} - E_i^{DW})$$

$$a_{i}^{1/2} \cdot E_{i}^{MD} + b_{i}^{1/2} = a_{i}^{2/2} \cdot E_{i}^{MD} + b_{i}^{2/2}$$

If $(\Phi_i \geq \Phi_{i-1} \land \Phi_i \leq \Phi_{i+1}) \lor (\Phi_i \leq \Phi_{i-1} \land \Phi_i \geq \Phi_{i+1}):$

$$a_i^{1/2} = a_i^{2/2}$$

else:

$$a_i^{1/2} = -a_i^{2/2}$$

For i = 1 the linear interpolation is given by eqations

$$a_{1}^{2/2} \cdot E_{1}^{UP} + b_{1}^{2/2} = a_{2}^{1/2} \cdot E_{2}^{DW} + b_{2}^{1/2}$$

$$\Phi_1 = a_1 \cdot  E_1^{MD} + b_1$$

Entire system of equations can be written as following matrix:

$$
\left(\begin{array}{cccc|c}
a_{1}^{2/2} \cdot E_{1}^{UP} & b_{1}^{2/2} & -a_{2}^{1/2} \cdot E_{2}^{DW} & -b_{2}^{1/2} & 0 \\
a_1^{2/2} \cdot  E_1^{MD} & b_1^{2/2} & 0 & 0 & \Phi_1 \\
a_{1}^{2/2} \cdot E_{1}^{UP} & b_{1}^{2/2} & -a_{2}^{1/2} \cdot E_{2}^{DW} & -b_{2}^{1/2} & 0
\end{array}\right)
$$