Here you find the recent updates of our challenge:

## 10 March 2026

- Final [[results & awards announced|awards-and-results]] during the [Symposium on AI & Reconstruction for Biomedical Imaging](https://www.ccpsynerbi.ac.uk/events/airbi/).

## 10 February 2026

- The final 2 new data-sets are available [NeuroLF_Esser_Dataset](https://petric.tomography.stfc.ac.uk/2/data/files/NeuroLF_Esser_Dataset/) and [Siemens_Vision600_thorax](https://petric.tomography.stfc.ac.uk/2/data/files/Siemens_Vision600_thorax/), bootstrapped from PETRIC1 data as before.
- Reminder: **PETRIC2 closes on 15 February 2026 23:59 (GMT)**. [Submission process](https://github.com/SyneRBI/PETRIC2/wiki#submission-via-github).

## 25 January 2026

- We've now fixed the GE_DMI4_NEMA_IQ `penalisation_factor.txt` and `reference_image.*`. All other input files remain the same. In the version that was originally uploaded, the penalisation factor was too high and did not correspond to the supplied reference image. 
- We've uploaded Mediso_NEMA_IQ data, bootstrapped from the PETRIC1 data.

## 17 January 2026

We've added 3 more example data sets. GE_DMI4_NEMA_IQ, GE_D690_NEMA_IQ, Siemens_Vision600_Hoffman.
You can download them from https://petric.tomography.stfc.ac.uk/2/data/ as usual.
You can check the corresponding scripts in `SIRF_data_preparation` on how these data were constructed by bootstrapping from the PETRIC1 data.

## 21 December

We've limited STIR's OpenMP threads (to 8) in order to reduce RAM usage (particularly for the Vision600 datasets) [#40](https://github.com/SyneRBI/PETRIC2/pull/40).

## 19 December

*Important:* We have discovered problems with our definition of the $\kappa$ factors used in the prior for the level of noise in the data used in PETRIC2. We have therefore switched to an alternative definition

$$
\kappa^2 = P^T . ((1 / (P.x + b + 0.0001)) * P.1 )
$$

with $P = D(m) A$ and $b = D(m) a$, see [[the forward model | Home#optimisation-problem-details]], and $x$ an image obtained by filtering the provided OSEM image with a 3D isotropic Gaussian of 8mm FWHM.
Implementation is [here](https://github.com/SyneRBI/PETRIC2/blob/37d5e8a6ccbcc910222a08961c75cc9a3abfd712/SIRF_data_preparation/create_initial_images.py#L81). You can find some more information in [#36](https://github.com/SyneRBI/PETRIC2/pull/36). Except for the initial 2 data-sets [NeuroLF_Hoffman_Dataset](https://petric.tomography.stfc.ac.uk/2/data/files/NeuroLF_Hoffman_Dataset/) and [Siemens_mMR_NEMA_IQ](https://petric.tomography.stfc.ac.uk/2/data/files/Siemens_mMR_NEMA_IQ/), all others are/will be generated with the new $\kappa$.

Please note that for your reconstruction software, nothing has to be changed.

We have now uploaded 3 more datasets (using the new $\kappa$), see [the data server](https://petric.tomography.stfc.ac.uk/2/data/files/). We will endeavour to upload more soon. (The existing Siemens mMR Nema and NeuroLF Hoffmann datasets will not be changed. New datasets for these acquisitions with new kappa will hopefully be made available.)

Finally, there have been 2 reports of segmentation faults for people running PETRIC2 on their own systems, caused by
- too many threads, see https://github.com/SyneRBI/PETRIC2/issues/38 for a work-around.
- out of memory, see https://discord.com/channels/1242028164105109574/1252651306779152535/1451578169307037766 and subsequent messages for a work-around.

If you have difficulties, we highly recommend you to submit a test version via GitHub, and of course communicate on Discord.

Our sincere apologies.

## 17 November

PETRIC2 is open! We currently have only limited training data available at https://petric.tomography.stfc.ac.uk/2/data, but more will follow in the next few days.