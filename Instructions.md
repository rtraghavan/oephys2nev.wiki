***Going through main_example.m***
---

In the src directory you'll find a script called main_example.m. It goes through a simple example of converting some data. It's the place to start if you want to use this code to convert your open ephys data.

The first section of the code is as follows:
[sortingParams] = getsortingparams();

This code brings up a set of query boxes. The first asks you what type of data you want to convert, a single file or a collection of files. It looks like this. 

<img src ="https://github.com/rtraghavan/oephys2nev/blob/dev/doc/Image1.png" width = "500">

Next a dialog opens that asks you can select where the file is stored or the folder in which the collection of files is stored. 

<img src ="https://github.com/rtraghavan/oephys2nev/blob/dev/doc/Image2.png" width = "500">

Next a box appears which asks you to specify some parameters for sorting. This include the filter order, the high and low pass filter cutoffs used to extract the spikeband signal, a multiplier which is used in calculating threshold crossings and a waveform length for the resulting spike snippets. 

<img src ="https://github.com/rtraghavan/oephys2nev/blob/dev/doc/Image3.png" width = "400">

Finally a box appears which asks you where you want to save the resulting .nev file that the code will create. You can also choose what that file will be called. It looks like this

<img src ="https://github.com/rtraghavan/oephys2nev/blob/dev/doc/Image4.png" width = "500">

---
At the end of this, you'll have a single structure with all the parameter values you need to do spike sorting. You can then execute the next two sections of code. The first section calls extractwaveforms, which does most of the work. It filters data, calculates threshold crossings and saves waveforms, timestamps, codes, etc...

[waveforms,timestamps,codes,info] = extractwaveforms(sortingParams.dataIdentifier,...,
    sortingParams.filterOrder,sortingParams.lowPassCutoff,sortingParams.highPassCutoff,...,
    sortingParams.thresholdMult,sortingParams.waveformLength);

The next line of code writes the data from the above section to a .nev file.  

[nevFile] = write2nev(sortingParams,waveforms,timestamps,codes,info,0);

You can then open the resulting .nev file in any program that is compatible with that data format. 