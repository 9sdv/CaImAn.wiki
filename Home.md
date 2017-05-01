Notes:
1) Memmap Files 
 -> do conversion from sima on scratch (how long can files on scratch stay around)
 -> Can memmap files be replaced with reading from h5 directly?
 -> Can we use the datatype as Float16 or is Float32 necessary

2) NaN-Removal
 -> Use CaImAn motion correction
   -> If yes, do we keep around both motion corrected and non-motion corrected versions

3) Inferred Traces
 -> give you signals from overlapping ROIs
 -> get transients
   -> use spike times as opposed to transients
   -> Place field detection uses start times and length (could not need the duration if using start times).

4) Hand drawn ROIs, keep the throw out and merge step

5) Can we seed the algorithm to work with the same set of ROIs across days?

5) Change the default number of cores to maybe ~4