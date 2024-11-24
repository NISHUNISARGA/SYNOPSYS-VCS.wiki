- login to cgwin and putty and vnc server
- in putty,
  - login using your user id and password 
  - type `vncserver` command to get the server number. 
             
              example : New 'vlsiguru5:26 (nisarga)' desktop is vlsiguru5:18

              Starting applications specified in /home/nisarga/.vnc/xstartup
              Log file is /home/nisarga/.vnc/vlsiguru5:18.log

- In the VNC server,
  - Search for the server IP 
  - example: 10.0.0.20:18
- in server 
  - use gvim filename.v or .sv to create a new file where we can write our code
- invoke the VCs,
  - in the terminal window 1st invoke the shell using the command `tcsh`
  - invoke the tool using the command `source /home/tools/synopsys/cshrc_synopsys`
         
         cshrc -> shell root configuration for synopsys. this will set the environment variables to run the synopsis.

- to run the tool : will keep the below commands in the `run.sh` file instead of giving manually.
   
  1. compilation - it will check the syntax errors
     - command:  ` vcs -full64 [options] file1 file2 `
     - options: 
          1. `-debug_access+all`  => used for fsdb
          2. ` -kdb `              => used for verdi
      
              
            fsdb --> fast signal database. this is required for observing the waveforms, debugging things etc.
           To get this we require the dumpfiles 
            - $fsdbDumpfile("ha.fsdb");  ->  ha indicate the halfadder example file
                                         -> Here, we are telling whatever Dumping happens under ha.fsdb file. For example, this will note down all the values for the variable inside the sub-file.

            - $fsdbDumpvars(0,tb);  -> tb indicate top most module
                                    -> used to plot the graph using the fsdb database.
            
            kdb --> database used by verdi tool to get the info from fsdb

     - once the compilation is done successfully the `simv file` will be the generator
- in run.sh file:
  - type the below command which will allow to access the fsdb file for running

     ` vcs -full64  -debug_accessor+all ha_tb.v `
     
     ` ./simv `
    
             simulation - here we run the simv file
                  ` ./simv `

  - in terminal window :
        
           - ls
           - chmod +x run.sh
           - ./run.sh
- once the simulation is over
   - to get the waveform in the tool use the below command
        -  ` verdi -ssf ha.fsdb `



## NOTE:

  ###   in terminal

           - gvim filename.v or .sv
           - tcsh
           - source /home/tools/synopsys/cshrc_synopsys
           - compilation: vcs -full64 -debug_access+all -kdb ha_tb.v
           - simulation: ./simv
           - keep in top file : $fsdbDumpfile("ha.fsdb");
                                $fsdbDumpvars(0,ha_tb);
           - verdi -ssf ha.fsdb

 ### in tool 

           - select dut 
           - right-click to search for add wave
           - add to wave window/ new window
           - save the signals under `.rc`
           - close the verdi tool
           - compile again 
           - do simulation
           - open the file option in the waveform window 
           - restore the signals by selecting the `.rc` file
           - click ok
           - use shift F/Z to fit the screen