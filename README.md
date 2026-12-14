# Examination of Optical Polarisation

Using a linearly polarised laser, half- and quarter-wave plates, a rotating analyser and a photodiode, I investigate how polarisation can be measured and changed. The notebook builds up from Malus' law to making circular and elliptical light, then identifies states of polarisation from their Stokes parameters.

![Malus' law fit with residuals](figures/malus_law.png)

## How the notebook is laid out

- **Alignment:** setting the laser polarisation by finding extinction, and why a minimum is easier to find than a maximum
- **Malus' law:** a fit of A cos²(θ − θ₀) gives a 2.7° analyser offset and residuals of 0.2%
- **Half-wave plate:** transmission follows cos²(2α), confirming the 2α rotation
- **Quarter-wave plate:** finding the fast and slow axes, then making circular light at 45°
- **Two QWPs in series:** aligned plates act as one half-wave plate, and the data show which one (reflection across the plates' shared fast axis). Crossed plates cancel
- **Stokes parameters:** five states match the predicted (cos 2θ, 0, −sin 2θ) to within 0.02, with a degree of polarisation within 2% of 1

![Measured states on the Poincaré sphere, lying on the predicted great circle](figures/poincare_sphere.png)

- **An unknown wave plate:** the Stokes and direct methods agree for one input. For the other, the Stokes data predict the analyser readings and show the setup changed between the two runs. The plate's retardance comes out at roughly 110°
- **Strain birefringence:** a crossed-polariser model explains where the maximum, 50% and minimum points were, and what bending the Perspex did

## Run it

```bash
pip install -r requirements.txt
jupyter notebook polarisation.ipynb
```

## About

I'm Kaiden Spero, a physics student at the University of Glasgow. I took these measurements with two lab partners in my third-year Honours lab (October 2026); the analysis and writing are my own. Since then I've added uncertainty estimates, a Stokes-vector prediction, and a second look at the results I couldn't explain at the time.
