The DSI toolbox comes with a precompiled artifact dictionary. Such a dictionary can be used under the assumption that it characterizes artifact scalp projections in a "universal" manner. There may be experiments, however, that may elicit particular artifacts not yet included in the precompiled dictionary. 

In this page we explain how to add new artifact components to the existing dictionary in the following three simple steps.

### Step 1: Run ICA on your data.
1. To launch the GUI use the function `CreateArtifactDictionary` of click on its menu item as shown in the figure below.
![](https://github.com/aojeda/dsi/blob/master/doc/CAD_menu_item.png)
2. Once the following GUI pops up

![](https://github.com/aojeda/dsi/blob/master/doc/CreateAD_GUI.png)

input a directory that contains several EEG files in the **.set** format. If the directory has a nested structure, we will pull **ALL** .set files, so the user needs to take measures to prevent working with replicated data.

3. Press `Run` to run an ICA pipeline on all the set files collected. The pipeline consists of 
   * EEGLAB default continuous rejection function `pop_rejcont`.
   * Common average reference.
   * Resampling to 128 Hz.
   * 0.5 Hz highpass FIR filtering.
   * Notch filters for possible 50 Hz and 60 Hz AC line noise.
   * Extended Infomax ICA.

### Step 2: Cluster IC scalp projections and select artifact components.
1. Press `Visualize` to visualize all the IC scalp projections compiled in the previous step using the t-sne algorithm. 
2. Find clusters using the k-means algorithm. When prompted, enter the number of clusters.
3. Repeate the process changing the number of clusters until clear artifact clusters form.
4. Use the `Selection` text imput to annotate the indices of the artifact scalp projections. For example, enter `3 10 13 14`, to denote that those are artifact scalp projections.

### Step 3: Add selected artifact centoids to the dictionary.
1. Press `Commit` to add the artifact centroids in the figure to the artifact dictionary.


