# Instructions for Shift Takers
 NOTE: In the instructions below, the pound sign, `# `, denotes comments, 
 and the `$` denotes the user terminal command-line input

### General Instructions:
Go to the main `cafe_online_replay` directory on the cdaq cluster: <br>

```sh
# Assuming you are on a desktop [hcdesk] machine in the Counting House, open a terminal and login to cdaql[1,2 3, 5 or 6]
$ ssh cdaql1
$ cd cafe-2022/cafe_online_replay 
```

### Updating the standard.kinematics:

### HMS/SHMS 50k Replay:
To monitor the detector response in both spectrometers, a sample of 50,000 event
replay is done on the HMS and SHMS separately. This monitoring is done on the most recent on-going run and its purpose is to access the quality of the detectors and quickly determine whether there are any issues that might need to be resolved. 
The 50k replay can be done simultaneously, provided the user has multiple tabs opened on the terminal.

```sh
# execute 50k HMS replay script
$ ./run_coin_hms.sh

# execute 50k SHMS replay script
$ ./run_coin_shms.sh
```

The script will automatically replay the most recent on-going run for up to 50,000 events. However, if the user wants to replay a different run with a particular number of events:

```sh
# execute 50k HMS replay script for specific run
$ ./run_coin_hms.sh <run_number> <event_number>

# execute 50k SHMS replay script for specific run
$ ./run_coin_shms.sh <run_number> <event_number> 
```

There is an additional option which is used to set a run as a **golden run**, and that can simply be done via:

```sh
# execute 50k HMS replay script for specific run
$ ./run_coin_hms.sh <run_number> <event_number> set-golden

# execute 50k SHMS replay script for specific run
$ ./run_coin_shms.sh <run_number> <event_number> set-golden

# numerical example: ./run_coin_shms 3288 75000 set-golden
```
If the `set-golden` option is used, then it will make a copy of the output ROOTfile and rename it with the '_golden.root' suffix in the name. The first production run will need to be set as the **golden run** so that subsequent runs can be compared to the golden one. <br>

The purpose of the **golden run** is that it be used as a benchmark to compare the detector pedestal values of the golden run with the present run. That way, a monitoring of the pedestals can be done for each detector, and one can assess the stability of the pedestals.

After 	50k replay event finishes, an onlineGUI will appear with the monitorin plots, and once the user cycles through all the histograms (and click Exit GUI in red square) the data will be ouputted to the following directories:

* `ROOTfiles/(s)hms50k/` : raw (not analyzed) ROOTfiles with the leaf-branch information
* `REPORT_OUTPUT/(s)hms50k/` : general run information, i.e., kinematics, scaler counts/rates, efficiencies, live time, etc. 
* `HISTOGRAMS/(s)hms50k/PDF/` : same plots from the onlineGUI, but saved in .pdf format

### CaFe Sample Replay:
If 50k replay monitoring is OK, (run will most likely still be on-going) analysis of a small sample can be done 
to get realistic estimates of the beam-on-target physics event rates, and extrapolate how long the data-taking should take.

```sh
# execute cafe sample replay script
./run_cafe_sample.sh <run_number> <kin_type> <optional_event_number>
```  
The required arguments are the `<run_number>` and `<kin_type>`. If no event number is specified, it will default to 100k events. 

### CaFe Full Production Replay:
The full production replay is similar to the sample replay, but now all events are replayed and many more variables will be
written to the output ROOTTree, making the process slower. Most importantly, the full replay REPORT information will be written to a .csv file automatically, where the user will be prompted to write a comment (or not) regarding any incident or observation regarding the run.
```sh
# execute cafe full replay script
./run_cafe_prod.sh <run_number> <kin_type> 
```
The `<kin_type>` specifies the type of study to be done and can be one of the following: <br>

* `<bcm_calib>` : reserved for BCM calibration run (only scaler data will be replayed)
* `<lumi>`      : reserved for target boiling (luminosity scan) runs on LH2 and LD2 targets
* `<optics>`    : reserved for SHMS optics study runs (with sieve slit inserted), expect rates to be smaller than usual
* `<heep_singles>` : reserved for H(e,e') elastic singles (using ONLY SHMS singles trigger)
* `<heep_coin>`    : reserved for H(e,e'p) elastic coincidence runs (using SHMS+HMS coincidence trigger)
* `<MF>`          : reserved for A(e,e'p) single proton knock-out in mean-field (MF) kinematics (Pm < 250 MeV/c) 
* `<SRC>`         : reserved for A(e,e'p) single proton knock-out in a short-range correlated pair (Pm ~ 300 - 700 MeV/c)

Each of these `<kin_type>` arguments triggers very specific analysis/cuts to be done which can be modified via external input parameter files: `UTILS_CAFE/inp/set_basic_cuts.inp` (changes are reserved for experts)

#### Technical Note on CaFe Sample/Production Replays:
The CaFe sample/production replays consist of multiple steps outlined as follows:
* `step1` raw data (.dat) file analyzed via Hall C (hcana) analyzer to generate .root file
  * during this stage, external calibration parameter / map files defined in the standard.database are read in by analyzer
  * raw output .root and .report files are placed under: <br>
    `ROOTfiles/sample/` or `ROOTfiles/prod/`  <br>
    `REPORT_OUTPUT/sample/` or `REPORT_OUTPUT/prod/` <br>

* `step2` The CaFe analysis code, `baseAnalyzer.cpp(.h)` reads the `ROOTfile` and `REPORT_OUTPUT` and does the following: 
  * a full detailed analysis with proper `<kin_type>`-dependent event-selection cuts
  * after full analysis replay, a report file will automatically be opened for evaluation by the shift crew
  * after shift crew closes report file, a .pdf file containing analysis plots will be opened for evaluation
  * the analyzed .root (histogram object) and .report (really a .txt file) files are placed under: <br>
    `CAFE_OUTPUT/ROOT/` <br>
    `CAFE_OUTPUT/REPORT/` <br>
    `CAFE_OUTPUT/PDF/` <br>

* `step3`(ONLY Production Replay) After a full analysis is completed and output written to the relevant directories, the 
information from `CAFE_OUTPUT/REPORT/` will be written to a .csv file, and the user will be prompted on-terminal to write a brief comment 
(or skip comment) relevant to the run in question. Then, the run information/user comment will be stored in a .csv file under: 
`UTILS_CAFE/runlist`, 
which the user may open to keep track of the runs being stored (but please **DO NOT** modify unless indicated otherwise)

#### Special Note on CaFe Sample/Production Replays for Optics:
If the `<kin_type>: optics` is used during cafe analysis replay, i.e.,
```sh
# execute cafe analysis script for optics
./run_cafe_sample.sh <run_number> optics
# ------- or ------
./run_cafe_prod.sh <run_number> optics
```
The specialized script: `UTILS_CAFE/online_scripts/plotOptics_modified.C` will be called during the analysis 
and an output optics file will be generated under the generic name: <br>

`CAFE_OUTPUT/ROOT/cafe_optics_prod(sample)_<run_number>_<evt_number>_sieve0.root` <br>

The ROOTfile will contain histogram objects relevant to the optics, in particular, the 
XY sieve pattern which can be cut (sliced) to select a near-the-edge sieve hole (use best judgement) and estimate
the number of counts/hole/foil (this should be done by Hall C optics experts Holly Szumila-Vance, Mark Jones or
Hall A optics expert, Dien Nguyen)


