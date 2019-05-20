# MATLAB 7.14 (2012a) standalone install on Docker image instructions

- on Docker image
- standalone = non-networked
(i.e. won't call mothership for license verification)

2018-08-24
Chantelle and Amon

---

MATLAB License Activation Code `10493-53401-08034-61370-80750`
(This was from UBC Connect, died in 2018-08-31. You can try it, good luck - or else you will need a MATLAB license somewhere)

**REACTIVATION**: 

If you get some error like "Activation cannot proceed", the MATLAB license expired. You'll need to reactivate the MATLAB install with a new license.

1. follow PART B to download `license.lic`. You'll need a Mathworks account with a MATLAB license (UBC students will have)

1. move to Docker image (easiest way is to just send it through the linked /data folder) and mv to `/root/.matlab/R2012a_licenses`

1. should be good to go. test that matlab works now with `/app/matlab_lol/bin/matlab`.

---


## PART A: Docker Setup
1. make a new directory where your docker image will be built from
2. make a new file called `Dockerfile`
    - insert these contents:
        ```
        FROM ubuntu:18.04
        RUN apt-get install -y net-tools
        WORKDIR /app
        COPY find_deets.sh /app
        ENTRYPOINT ./find_deets.sh
        ```
    - *(note: `sudo apt-get install -y net-tools` is to get `ifconfig`)*
3. make another file called `find_deets.sh` in the same directory as your `Dockerfile`
    - insert these contents:
        ```
        #!/bin/bash  
        ifconfig eth0
        whoami
        ```
4. run `docker build -t deetsimg .`
5. run `docker run --security-opt seccomp:unconfined deetsimg`
6. we get output we need for the next section:
   - MAC address from `ifconfig eth0` (eg. `02:42:ac:11:00:02`)
   - computer login name from `whoami` (should be `root` for docker)
7. if `ifconfig eth0` didn't work, replace in .sh file with `ifconfig eth1`
8. if that still doesn't work, consult https://www.mathworks.com/matlabcentral/answers/101892-what-is-a-host-id-how-do-i-find-my-host-id-in-order-to-activate-my-license?s_tid=srchtitle

## PART B: Getting the files we need

1. Sign in to https://www.mathworks.com/licensecenter/ (make an account with a ubc email if you don't have)

2. Associate to License and paste Activation Code to activate MATLAB license.

3. Back to License Center > Install and Activate > Activate to Retrieve License File 

4. Getting standalone license files:
    a. click Activate a Computer
    b. Release: R2012a
    c. Operating System: Linux 
    d. Host ID: <host ID from previous step, `02:42:ac:11:00:02` for docker image>
    e. Computer Login Name: <whoami from previous step, should be `root` for docker image>
    f. activation label: <name it whatever>
    
5. is the software installed? (answer **NO** if first time, **YES** if reactivating)

6. download **license file**: `license.lic`. if installing, continue with steps.

7. copy **file installation key** somewhere

8. Go to Licenses and download these three things:
    a. R2012a > Linux 64 bit
    b. you only want one product: MATLAB (7.14)
    c. download the three zips:
    
    * `matlab_R2012a_glnxa64_installer.zip`
    * `MATLAB714_common.zip`
    * `MATLAB714_glnxa64.zip`

9. unzip `matlab_R2012a_glnxa64_installer.zip`

## PART C: Silent (non-interactive) install configuration

1. From the unzipped installer folder, open `installer_input.txt`. Uncomment and add the following (leave omitted params commented out)

    a. `destinationFolder=/app/matlab_7.14_standalone`
    
    b. `fileInstallationKey=`**<paste installation key from earlier>**
    
    - e.g: `fileInstallationKey=50010-58455-50480-58916-61562-08490-00992-13018-18260-33643-00836-35958-14912-35938-27184-43672`
        
    c. `agreeToLicense=yes`
    
    d. `outputFile=/app/`**<wherever you want for an output log>**
    
    e. `mode=silent`
    
    f. `activationPropertiesFile=/app/matlab_R2012a_glnxa64_installer/activate.ini`
    - (or wherever you have all these files in docker, see next part if it doesn't work)
    
2. In the same folder, open `activate.ini` and edit:

    a. `isSilent=true`
    
    b. `activateCommand=activateOffline`
    
    c. `licenseFile=/app/license.lic`
    

## PART D: Moving MATLAB into Docker

1. move the unzipped installer folder, and the two other zipped files into the docker build directory
2. move a copy of the license file `license.lic` into the docker build directory
3. edit your dockerfile
    - contents should now look like this:
    ```
    FROM ubuntu:18.04
    RUN apt-get install -y net-tools
    WORKDIR /app
    COPY . /app
    RUN mkdir /app/matlab_7.14_standalone
    RUN cd /app/matlab_R2012a_glnxa64_installer && ./install -inputFile /app/matlab_R2012a_glnxa64_installer/installer_input.txt

    ENTRYPOINT ./start_matlab.sh
    ```
4. make file called `start_matlab.sh` with these contents
    ```
    #!/bin/bash
    /app/matlab_7.14_standalone/bin/glnxa64/MATLAB -nodisplay
    sleep 1000000
    ```

4. run `docker build -t deetsimg .`
5. run `docker run deetsimg`
6. expected output:
    ```
    chantelle@penny:/media/chantelle/storage/projects/stat/docker-test$ docker run testimg
    Warning: Unable to load Java Runtime Environment: libjvm.so: cannot open shared object file: No such file or directory
    Warning: Disabling Java support

                            < M A T L A B (R) >
                  Copyright 1984-2012 The MathWorks, Inc.
                    R2012a (7.14.0.739) 64-bit (glnxa64)
                              February 9, 2012

 
    To get started, type one of these: helpwin, helpdesk, or demo.
    For product information, visit www.mathworks.com.
    >> 
    ```
7. run `docker container ls` and note running container id
8. then run `docker kill <container_id>` to end, this is because of the `sleep 10000` will leave the process running for like a year


---
Hurray we did it. Now you can run MATLAB scripts with `/app/matlab_7.14_standalone/bin/glnxa64/MATLAB -nodesktop -r <scriptname>` inside your docker image with the shell script