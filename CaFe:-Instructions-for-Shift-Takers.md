# Instructions for Shift Takers
 NOTE: In the instructions below, the pound sign, `# `, denotes comments, 
 and the `$` denotes the user terminal command-line input

### Life Cycle of a CaFe Run
For a tale of the Life Cycle of a CaFe run, please refer to (strongly encouraged for new students/shift takers):
[CAFE_Run_LifeCycle_pdf.pdf](https://github.com/Yero1990/cafe_online_replay/files/9580959/CAFE_Run_LifeCycle_pdf.pdf)


### General Instructions:
Go to the main `cafe_online_replay` directory on the cdaq cluster: <br>

```sh
# Assuming you are on a desktop [hcdesk] machine in the Counting House, open a terminal and login to cdaql[1,2]
$ ssh cdaql1

# the following command will automatically setup the environment and take the used to the cafe online analysis directory
$ go_analysis_cafe
```

### How-TO: Access cdaq machines remotely:
If you want to access cdaq machines remotely to monitor online live data-taking, please follow the instructions below.
Before trying to access computers beyond the hall gateway, please make sure you have a 6-digit pin + MobilePASSS
(if not sure, please contact JLab IT to verify) 

```sh
# to access machine remotely
$ ssh -Y user@hallgw.jlab.org

# you will be prompted to enter your password (1st Authentication)
$ (user@hallgw.jlab.org) Password: personal 6-digit + MobilePASS pseudorandomly-generated 6-digit pin

# you will be prompted to enter Hall C cdaq machines password (2nd Authentication) --contact me for this password
$ [user@hallgw4]~%  ssh -Y cdaq@cdaql1
$ cdaq@cdaql1's password: 

```

### How-TO: Update standard.kinematics (**IMPORTANT!**):
For every kinematic change during the experiment (i.e., beam energy, target, spectrometer angle/momentum), it is 
crucial that the `DBASE/COIN/STD/standard.kinematics` file be updated accordingly before doing data analysis replay. 
The file has the following structure (as an example):

```sh
# Standard Kinematics File for CaFe Fall-2022
#
# Loop 1: 10 cm Liquid Deuterium (LD2)
# Loop 2: 10 cm Liquid Hydrogen (LH2)
#
# Need to set htheta_lab to a NEGATIVE value
# Need to set ptheta_lab to a POSITIVE value
#
# CaFe TARGET MASS (amu) 
# 1H   gtargmass_amu = 1.00794
# 2H   gtargmass_amu = 2.014101
# Be9  gtargmass_amu = 9.012182 
# B10  gtargmass_amu = 10.0129370
# B11  gtargmass_amu = 11.009306
# 12C  gtargmass_amu = 12.0107
# Ca40 gtargmass_amu = 39.962590863
# Ca48 gtargmass_amu = 47.95252276
# Ti48 gtargmass_amu = 47.9479463
# Fe54 gtargmass_amu = 53.9396147
#
# for dummy runs, we want to analyze as if it were LH2 (or LD2), so keep the mass as is (either for 1H or 2H)
# 27Al gtargmass_amu = 26.98153  (Dummy target should be analyzed as 1H, since it is the background underneath)

# Carbon Hole Run
3242
gpbeam = 10.600
gtargmass_amu = 12.0107
htheta_lab = -37.2900
ptheta_lab = 12.200
hpcentral = 2.93814
ppcentral = 8.5342488
ppartmass = 0.0005109
hpartmass = 0.93827231

# H(e,e'p) Elastic Check
3243 - 999999
gpbeam = 10.600
gtargmass_amu = 1.00794
htheta_lab = -37.2900
ptheta_lab = 12.200
hpcentral = 2.93814
ppcentral = 8.5342488
ppartmass = 0.0005109
hpartmass = 0.93827231

# and so on . . .
```

For each kinematic change, the user must set the run range to be from the initial run to some large number, (i.e., 999999)
if the last run in the range has not yet been determined. Once the last run of the specified kinematic setting is set, 
copy/paste the entire block specifying the kinematics and change the run range, as well as update with the new kinematic setting.
It is also encouraged to put comments at the beginning of each block to indicate what type of study is being undertaken.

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

#### Special Note on CaFe SHMS Hodoscope HV Study:
To turn OFF PMTs from the SHMS Hodoscopes, please follow the images below:
(The HV GUI is visible in one of the Counting House Computers, or you can ask RC)

![shms_hv_gui_step1](https://user-images.githubusercontent.com/16841706/181837046-c341aebf-1144-4786-b6fa-c7319c1f38aa.jpg)
![shms_hv_gui_step2](https://user-images.githubusercontent.com/16841706/181837365-0586b394-2561-4dc3-9a08-b8dd94cd2e84.jpg)

![shms_hv_gui_step3](https://user-images.githubusercontent.com/16841706/181837601-96912379-2b36-4257-96cd-444e654833d9.jpg)

