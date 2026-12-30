<!--
SPDX-FileCopyrightText: Contributors to the Transformer Thermal Model project

SPDX-License-Identifier: MPL-2.0
-->

# Paper aging

TTM calculates the thermal aging of the transformer winding
paper from its hot-spot temperature profile. It follows the
relative aging rate equations in IEC 60076-7:2018.

The relative aging rate, \(V\), is calculated at each time step. For normal
(non-thermally upgraded) paper:

$$
V = 2^{(\theta_\mathrm{h} - 98) / 6}
$$

For thermally upgraded paper:

$$
V = \exp\left(\frac{15000}{383} -
    \frac{15000}{\theta_\mathrm{h} + 273}\right)
$$

Here, \(\theta_\mathrm{h}\) is the hot-spot temperature in °C. A rate of
\(V = 1\) represents one equivalent day of paper aging per actual day. This
occurs at 98 °C for normal paper and 110 °C for thermally upgraded paper. TTM
integrates the rate over the temperature profile to calculate total equivalent
aging in days.

The aging rate depends directly on the hot-spot temperature.
Higher load leads to a higher hot-spot temperature, which can make the
calculated aging rate rise rapidly.

TTM implements the equations from IEC 60076-7:2018; since the aging model
has been taken from the IEC directly, it has not been additionally validated.
