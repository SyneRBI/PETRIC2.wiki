Here you find the recent updates of our challenge:

## 17 November

PETRIC2 is open! We currently have only limited training data available at https://petric.tomography.stfc.ac.uk/2/data, but more will follow in the next few days.

## 19 December

*Important:* We have discovered problems with our definition of the $\kappa$ factors used in the prior for the level of noise in the data used in PETRIC2. We have therefore switched to an alternative definition

$$
\kappa^2 = P^T . ((1 / (P.x + b)) * P.1 )
$$

with $P = D(m) A$ and $b = D(m) a$, see [[the forward model | Home#optimisation-problem-details]].
Implementation is [here](https://github.com/SyneRBI/PETRIC2/blob/37d5e8a6ccbcc910222a08961c75cc9a3abfd712/SIRF_data_preparation/create_initial_images.py#L81). You can find some more information in [PR #36](https://github.com/SyneRBI/PETRIC2/pull/36). Except for the initial 2 data-sets [NeuroLF_Hoffman_Dataset](https://petric.tomography.stfc.ac.uk/2/data/files/NeuroLF_Hoffman_Dataset/) and [Siemens_mMR_NEMA_IQ](https://petric.tomography.stfc.ac.uk/2/data/files/Siemens_mMR_NEMA_IQ/), all others are/will be generated with the new $\kappa$.

Please note that for your reconstruction software, nothing has to be changed.

We have now uploaded 3 more datasets (using the new $\kappa$), see [the data server](https://petric.tomography.stfc.ac.uk/2/data/files/). We will endeavour to upload more soon.