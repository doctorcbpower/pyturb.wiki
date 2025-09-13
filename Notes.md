## The Kolmogorov Turbulent Spectrum

Assume turbulent fluid has a high-Reynolds-number ($Re=uL/\nu$, where $u$ is the flow speed, $L$ is length, and $\nu$ is the kinematic viscosity) and is incompressible ($\partial\rho/\partial t=0$). At sufficiently small scales (inertial range), the turbulence is statistically isotropic; energy is injected at large scales and cascades without dissipation down to smaller scales. The cascade rate of kinetic energy per unit mass, $\varepsilon$, is constant across scales in the inertial range.

From dimensional arguments, we can deduce the energy spectrum $E(k)$ (energy per unit wavenumber). Note that

$$
[E(k)] = \text{(velocity)}^2 / \text{wavenumber} = L^3/T^2
$$

with physical quantities $k$ (wavenumber, $1/L$) and $\varepsilon$ (energy cascade rate, $L^2/T^3$). Dimensionally, we expect

$$
[E(k)] = L^3/T^2 = [\varepsilon]^ak^b = (L^2/T^3)^a L^{-b} \implies 2a+b=3,~~2a=3~~\therefore a=2/3,~~b=-5/3.
$$

From this, we conclude,

$$
E(k) \propto \varepsilon^{2/3} k^{-5/3}.
$$

For a 3D turbulent fluid, we require the isotropic 3D energy spectrum $P(k)$ (power per Fourier mode), 

$$
P(k) \sim \frac{E(k)}{4 \pi k^2} \propto k^{-11/3}
$$

which means that the amplitude scales as

$$
|\tilde{v}(k)| \propto \sqrt{P(k)} \propto k^{-11/6}
$$

The total energy is

$$
E_\text{tot} = \int E(k) dk = \int 4 \pi P(k) k^2 dk. 
$$

We can use this as a sanity check.