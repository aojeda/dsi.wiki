# `pop_inverseSolution`

Use this function for performing the distributed source estimation of non-overlapping and consecutive segments of EEG data, trial by trial using the `PEB+` (Parametric Empirical Bayes with additions) solver. For the lack of a better reference, if you use this function please cite the two-stage sparse Bayesian learning algorithm described [here](https://doi.org/10.1016/j.neuroimage.2018.03.048). 

We will replace the reference above by a more accurate one in a couple of weeks once our paper is out.

```matlab
EEG = pop_inverseSolution(EEG, windowSize, saveFull);
```

Input arguments:

* `EEG`: EEGLAB's structure with a valid `EEG.etc.src.hmfile` field, otherwise it calls `pop_forwardModel` to compute the forward model,
* `windowSize`: number of consecutive samples used to estimate a block of source time series. Every `windowSize` samples, we update the parameter that controls the sensor noise variance `lambda` and the sparsity profile of the sources `gamma` (see referenced paper above). The default is 40 ms block, which can be calculated as `round((40/1000)*EEG.srate)`.
* `saveFull`: if true, saves the full inverse solution tensor, otherwise it only saves the tensor collapsed within ROIs (regions of interest). The default is true.

Output arguments:

* `EEG.etc.src.actFull`: a tensor of number of sources by `EEG.pnts` by `EEG.trials` that contains the source time series,
* `EEG.etc.src.act`: same as `EEG.etc.src.actFull` but the first dimension is colapsed within ROIs that correspond to the atlas in the head model, resulting in a tensor of number of ROI by `EEG.pnts` by `EEG.trials`,
* `EEG.etc.src.roi`: cell array of ROI labels.

