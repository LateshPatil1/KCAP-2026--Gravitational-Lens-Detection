# Week 4: Real Hubble lenses

This is the week where we find out if any of this actually works. We download real Hubble images of lenses from the SLACS survey, run the networks we trained on simulations on them, and compare what they give with the Einstein radii that astronomers have published. Nobody knows the true answer for a real lens, so the published values are the best we can compare against, but they were measured by fitting models too and they have their own errors.

## Code

The notebooks are in the `Code` folder, and you need to run them in order.

| Notebook | What it does | GPU? |
|---|---|---|
| `get real lenses.ipynb` | Downloads the Hubble images and cuts them to the same size as our simulations | No |
| `real lenses.ipynb` | Runs the CNN and the ensemble on them, removes the lens galaxy's light and compares with published values | No |

## Before you start

You'll need your `cnn.pt` from Week 2, the ensemble files `ens_*.pt` from Week 3 and the `data` folder with `train.npz` and `test.npz`. Install astroquery as well, which is what we use to search the Hubble archive.

    pip install astroquery

The first notebook needs internet and downloads one image per lens, which is a fair amount of data, so run it somewhere with a decent connection. It skips the download if the images are already there, so you can run it again without downloading everything twice.

You'll also have to fill in a small table of published values by hand from the Bolton et al. (2008) paper. The second notebook makes the file for you and tells you what to do.

## Notes

### SLACS

SLACS stands for the Sloan Lens ACS Survey. They looked through spectra of massive galaxies from the Sloan Digital Sky Survey and picked out the ones that had emission lines from a second galaxy much further away, which means two galaxies lined up along our line of sight. Then they took Hubble images of those to check which were actually lensed, and about 85 turned out to be lenses. Most of the lens galaxies are big elliptical galaxies at a redshift of around 0.2, and their Einstein radii are mostly between about 0.8 and 1.8 arcsec, which is inside the range we trained on.

### Getting the images to match our simulations

The network only knows what our simulated images look like, so the real images have to be made as close to that as we can. That means the same pixel scale (0.05 arcsec per pixel, which is what the drizzled Hubble images already use), the same size of 96 x 96 pixels, the lens galaxy in the middle and the background subtracted. The first notebook does all of this and skips any image where the pixel scale is different.

We only compare the Einstein radius this week. It's the same whichever way the image is rotated or flipped, but ellipticity and shear aren't, and the Hubble images aren't necessarily the same way round as our simulations. So we'd need to sort out the orientation before comparing those, and we'll leave it for now.

### The lens galaxy's light

This is the biggest difference between our training images and the real ones. In the real images there's a bright galaxy sitting right in the middle, often much brighter than the arcs, and our networks have never seen one. The second notebook tries two things. First it runs the networks on the raw images, and then it fits a smooth model of the lens galaxy, subtracts it and runs them again. The subtraction isn't perfect. The arcs pull the fit towards them, and it usually leaves a ring or a hole near the centre because the real blurring of the telescope isn't the simple shape we assume, so look at the subtracted images before you trust the numbers.

### Other things that are different

Real images also have neighbour galaxies, cosmic ray hits that weren't cleaned out, and source galaxies that are clumpy and irregular and not smooth blobs like ours. The telescope's blur (the PSF) has wider wings than the Gaussian we trained with. And the exposure times and noise levels aren't the same as our simulations either. Any of these can throw the network off, and part of this week is working out which ones matter.

### Comparing with published values

Different papers define the Einstein radius in slightly different ways for elliptical lenses, and they use different mass models, so the same lens can have values that differ by a few percent between papers. Don't read too much into small differences, and if everything is off by the same amount it could just be the definition. Big differences are the interesting ones.

### What to expect

It probably won't work as well as on the simulations. In Week 3 the error bars already stopped being honest on the harder simulated set, and real images are harder than that. That's fine. What we want this week is to measure how big the gap is and find out why it's there, because that's what tells us what to fix in Week 5.

## Reading

### Main papers

**1. Bolton et al. (2008), The Sloan Lens ACS Survey. V. The Full ACS Strong-Lens Sample**
https://arxiv.org/pdf/0805.1931
The main SLACS paper and where the published Einstein radii come from. You don't need to read all of it, but read how they modelled the lenses and find the table of SIE results, since you'll need it for the second notebook.

**2. Schuldt et al. (2021), HOLISMOKES IV: Efficient mass modeling of strong lenses through deep learning**
https://arxiv.org/pdf/2010.00602
They trained a network on simulations made from real survey images, so it already has the lens galaxy's light and the real noise in it, and then tested it on real lenses. Very close to the problem we have this week.

**3. Shajib et al. (2021), Dark matter haloes of massive elliptical galaxies at z ~ 0.2 are well described by the Navarro-Frenk-White profile**
https://arxiv.org/pdf/2008.11724
They modelled 23 SLACS lenses with lenstronomy, the same software we're using. Section 2 and 3 are the useful parts, about how they handled the lens light and the PSF.

### Supporting papers and resources

- Bolton et al. (2006), The Sloan Lens ACS Survey. I: https://arxiv.org/pdf/astro-ph/0511453
  How SLACS found its lenses. Short and easy to read if you want the background.
- Tan et al. (2024), Project Dinos I: https://arxiv.org/pdf/2311.09307
  Another set of models for SLACS lenses, done with an automated pipeline. Useful if you want a second published value to compare with.
- Swierc et al. (2023), Domain Adaptation for Measurements of Strong Gravitational Lenses: https://arxiv.org/pdf/2311.17238
  About training networks so they work better on data that looks different from the training set. Good to skim before Week 5.
- astroquery MAST documentation: https://astroquery.readthedocs.io/en/latest/mast/mast.html
  If the download cell breaks, this is where to look.
- astropy FITS documentation: https://docs.astropy.org/en/stable/io/fits/
  How to open and read FITS files.

## By the end of the week you should have

- cutouts of at least 15 real lenses, and a filled in `published.csv`
- the plot of predicted against published Einstein radius, before and after removing the lens light
- the fraction of lenses where the published value is inside the ensemble's error bar
- a short list of the worst lenses and why you think each one went wrong

If you get stuck on something, post it in the group with the error and what you've already tried.
