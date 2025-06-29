Welcome to the SBNsetupsuta.github.io wiki!

## For setting up your VNC (it’s faster and recommended if you are remote)

**step1** : Copy the following text into your local (e.g. laptop's) $HOME/.ssh/config.  If the config file does not exist, create it..

```
Host sbndgpvm03
  HostName sbndgpvm03.fnal.gov
  User yadav
  ForwardAgent yes
  ForwardX11 yes
  ForwardX11Trusted yes
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  LocalForward 5901 localhost:64855
```

Change username and sbndgpvm number (if you prefer any other machine out of four we have)


## Getting the files and the events to see on the event display

**step1** : ssh -Y username@sbndgpvm03.FNAL.GOV  
**step2** : sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh  
**step3** : source /cvmfs/sbnd.opensciencegrid.org/products/sbnd/setup_sbnd.sh  
**step4** : go to your app area (cd /exp/sbnd/app/users/<username>)  
**step5** : setup sbndcode v09_93_01_02  
**step6** : setup fife_utils  
**step7** : You can check the available files in the run number you are interested in by running samweb -e sbnd list-files "run_number 18115 and data_tier decoded-raw" (it uses run_number 18115, but change it according the run you are interested in)  
**step8** : Copy one file out of the printed ones and run this command to get the location of the file (samweb -e sbnd locate-file <filename>)  
**step9** : Get the filename with full path (For ex : pnfsToXRootD /pnfs/sbn/data_add/sbn_nd/poms_production/data/MCP2025A_CalibData_LArv10/v10_04_03/decoded-raw/filtered/crossingmuon/e0/decoded-raw_filtered_data_EventBuilder7_art1_run18115_3_strmCrossingMuon_20250111T110516-e0e15efb-02b7-932d-e857-604382b67c6b.root)  
**step10** : pnfsToXRootD <filename_with_full_path> (output will look something like this “root://fndcadoor.fnal.gov:1094/pnfs/fnal.gov/usr/sbn/data_add/sbn_nd/poms_production/data/MCP2025A_CalibData_LArv10/v10_04_03/decoded-raw/filtered/crossingmuon/e0/decoded-raw_filtered_data_EventBuilder7_art1_run18115_3_strmCrossingMuon_20250111T110516-e0e15efb-02b7-932d-e857-604382b67c6b.root”)

Now the output of step10 will be the file you will be using for looking at the events on the event display.
So, maybe save this output from step10 path to a .txt file 



## Running TITUS for event display

**step1** : Connect to the gpvm using "ssh sbndgpvm03" (and -NOT- "ssh sbndgpvm03.fnal.gov")  
**step2** : source /nashome/d/dbrailsf/setupVNC.sh   
**step3** : sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh 
Ignore the instructions that will pop-up on the screen. You have already done the setups mentioned here.  
**step4** : Open your vnc client on your localmachine (e.g. laptop) and point it towards 'localhost:5901'.  On a mac, run 'open vnc://localhost:5901' in a new terminal window  
**step5** : source /exp/sbnd/app/users/sbnd/static_evd/setup.sh  
**step6** : set token using these command  
(kx509  
voms-proxy-init -noregen -rfc -voms 'fermilab:/fermilab/sbnd/Role=Analysis')  
**step7** : evd.py -s <output_file_from_step10_of_getting_the_file_section>

