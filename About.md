**What's oephys2nev**
--- 
Oephys2nev is a repository of matlab functions that written to convert .continuous format open ephys files
into a .nev format that can be opened by spike sorting programs like plexon offline sorter, spike2, or plexon offline sorter.

**Requirements**
---
1. Matlab. This code has been thoroughly tested on Matlab 2016b. It will work with later versions, and may well work with earlier ones but these have not been tested yet. 

2. Matlab's signal processing toolbox

3. [Analysis Tools](https://github.com/open-ephys/analysis-tools) from the open ephys github page. You will need to either clone or download the repository and add its path to the matlab search path.

4. This repository. Clone or download the oephys2nev repository and add it to the matlab search path. In particular add the src directory. 

This code is in part based on plx2nev written by [Matt Smith](http://www.smithlab.net)

Author: Ramanujan Raghavan
Version: 2.0
Last updated: January 31,2017
If you have issues, [let me know](https://github.com/rtraghavan/oephys2nev/issues)
