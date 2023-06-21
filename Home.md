Welcome to the astro_scripts_uibk wiki!

Here you find the [Code Documentation](https://alex-ebi.github.io/astro_scripts_uibk/).

astro_scripts_uibk is a collection of small functions, I use for working with spectra.
I don't use classes, because they can become a bit rigid in their use.

The main input and output format are np.arrays, which streamlines everything.
So spectra are always in an array, like `np.array([wavelength, flux])`, where wavelengths are always in Angstroms.
Some functions can also be used with different units.