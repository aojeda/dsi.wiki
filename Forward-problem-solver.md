#### `pop_forwardModel`
Use this function to:
1. Coregister the sensor positions in the `EEG` structure with a template.
2. Compute the lead field matrix.

```matlab
EEG = pop_forwardModel(EEG, hmfile, conductivity, orientation);
```
Input arguments:

* `EEG`: EEGLAB's structure with nonempty `EEG.chanlocs` structure.
* `hmfile`: file path to the template head model on disk.
* `conductivity`: conductivity of each layer of tissue, scalp, skull, brain. The default value is: `[0.33, 0.022, 0.33]` in S/m units, which is based on [this](http://www.sciencedirect.com/science/article/pii/S016502700900497X) paper.
* `orientation`: if true, computes the orientation-free lead field, otherwise it constrain the dipoles to be normal to the cortical surface.

Output:
`EEG`: EEGLAB's structure where `EEG.etc.src.hmfile` points to the saved head model file (usually located next to the *.set* file) containing the computed forward model.

This function may or may not pop up a GUI depending on whether the co-registration process is needed. Learn more about co-registration [here](https://github.com/aojeda/headModel/blob/master/doc/coregistration.md).
