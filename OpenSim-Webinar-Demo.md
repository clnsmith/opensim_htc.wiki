The demo is broken into two sections: [windows_demo](windows_demo) and [osg_demo](osg_demo). The windows_demo shows how to run a nominal flexion-extension simulation using the OpenSim 3.3 GUI on a standard windows PC. The osg_demo shows how to run a monte carlo analysis using OpenSim on the Open Science Grid.    

# windows_demo 

This example shows how to run a nominal passive flexion-extension simulation with the 6 DOF knee model using the windows OpenSim 3.3 GUI. The files needed for the demo can be found [here](https://github.com/clnsmith/opensim_htc/tree/master/webinar_demo/windows_demo).

## Model

<img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/tka_model.jpg" width="150" >

The model is a three body (femur, tibia, patella) representation of a total knee replacement. It is a simplified version of the model used by [Smith et al, 2016](https://www.ncbi.nlm.nih.gov/pubmed/26769446). It contains a 6 DOF tibiofemoral joint with elastic foundation contact between the femoral component and the tibial insert. The patellofemoral joint kinematics are constrained as functions of the tibiofemoral flexion angle. The bone and component geometries are from the dataset released for the sixth competition of the [Grand Challenge to Predict In Vivo Knee Loads](https://simtk.org/projects/kneeloads)(although they have been remeshed to speed up contact calculations). 

The ligaments in the model are represented using the [UWLigament Plugin](https://simtk.org/projects/uwsimulation). See Smith et al (2016) for details of their implementation. Ligament attachments were manually placed on the bone geometries based on anatomical descriptions in the literature. Ligament Stiffness and Reference Strain (ligament strain in the default model pose, a parameter to set slack length) were estimated based on the experimental literature and other multibody models. Note that the Stiffness and Reference Strain parameters are different in this model than Smith et al, 2016. The values used in this model appear to result in more numerically stable simulations using the default OpenSim integrator.    

Files include:
* tka_knee_6DOF_TF.osim
* femur_component_contact.obj
* tibia_insert_contact.obj
* UWLigamentPlugin.dll
* UWLigamentPlugin.h

If you use this model, please cite the following publications:

Smith, C. R., Vignos, M. F., Lenhart, R. L., Kaiser, J., & Thelen, D. G. (2016). The Influence of Component Alignment and Ligament Properties on Tibiofemoral Contact Forces in Total Knee Replacement. _Journal of Biomechanical Engineering_, 138(2), 021017.

Lin, Y.C., Walter, J.P., Banks, S.A., Pandy, M.G., and Fregly, B.J. (2010) Simultaneous prediction of muscle and contact forces in the knee during gait. _Journal of Biomechanics_ 43, 945-952.

Fregly, B.J., Besier, T.F., Lloyd, D.G., Delp, S.L., Banks, S.A., Pandy, M.G., and D'Lima, D.D. (2012) Grand challenge competition to predict in vivo knee loads. _Journal of Orthopaedic Research_ 30, 503-513.

## Simulation

<img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/tka_flex_60.gif" width="400">

The demo simulation represents passive (no muscle contribution, driven by an external load (robot or surgeon's hands)) flexion-extension task. The simulation is performed using the OpenSim Forward Dynamics Tool. The tibiofemoral flexion angle is prescribed to 0* for 0.5s (settle period), then flexes to 60* over 1.5s and extends back to 0* over 1.5s. All 5 other tibiofemoral DOFs are unconstrained, and thus evolve naturally as a result of the ligament and contact forces. 

## Instructions

_The files needed for the demo can be found [here](https://github.com/clnsmith/opensim_htc/tree/master/webinar_demo/windows_demo)._

1. Place the ligament plugin [files](https://github.com/clnsmith/opensim_htc/tree/master/webinar_demo/windows_demo/plugin) (`UWLigamentPlugin.dll` and `UWLigamentPlugin.h`) in C:\OpenSim 3.3\plugins (this might be different depending on where OpenSim is installed [instructions](http://simtk-confluence.stanford.edu:8080/display/OpenSim/Using+Plugins)).The ligament plugin is for 64 bit OpenSim versions only, if you are using a 32 bit OpenSim, you will need to build the library yourself from the [source](https://simtk.org/projects/uwsimulation). 

2. Open the OpenSim GUI and load the plugin (Tools -> User Plugins -> UWLigamentPlugin.dll)

3. Open the `tka_knee_6DOF_TF.osim` Model file (File -> Open Model...)

4. Open the forward tool (Tools -> Forward Dynamics...)  

5. Load settings file (Load... -> `forward_settings.xml` )

6. Run simulation (Run)

<img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/forward_tool_fig.JPG" width="400">


7. Simulation results are written to the "results" folder. Use the GUI to playback the simulation and the Plot Tool to visualize simulated kinematics and contact forces. 


# osg_demo

This demo shows how to use the [OSG connect](https://osgconnect.net/) access portal to perform OpenSim simulations in parallel on the [Open Science Grid](https://www.opensciencegrid.org/). Specifically, the model and simulation described in the [windows_demo](windows_demo) are used to perform a monte carlo analysis in which ligament stiffness parameters are sampled from normal distributions. 

The files for this demo are located [here](https://github.com/clnsmith/opensim_htc/tree/master/webinar_demo/osg_demo)

To run jobs on the Open Science Grid, you will need to apply for an account through [OSG connect](https://osgconnect.net/). 

## Monte Carlo Overview

## Instructions

### 1. Generate Models

The OpenSim MATLAB API is used to read in the nominal model file and generate 1000 model files in which the ligament stiffness parameters are sampled from normal distributions. You must have the OpenSim MATLAB scripting environment setup in order to complete this step ([instructions](http://simtk-confluence.stanford.edu:8080/display/OpenSim/Scripting+with+Matlab)). The distributions are parameterized as follows:

| Ligament Distributions | |
| --- | --- |
| Mean | nominal model value |
| Standard Deviation | 30% of the nominal model value |


  1. Run `opensim_htc/webinar_demo/osg_demo/model_generation/generate_models.m` in MATLAB
        
       This will read the nominal model located at:   `opensim_htc\webinar_demo\osg_demo\model_generation\nominal_model\tka_knee_6DOF_TF.osim`
       
       and generate 1000 model files in numbered folders at: `C:\github\opensim_htc\webinar_demo\osg_demo\osg_upload\input_data`

 

### 2. Upload input files to OSG

  1. Download and install WinSCP [link](https://winscp.net/eng/download.php) 

  2. Open WinSCP and setup login for OSG connect. Select `New Site`, enter the following info, then press `Save`.  
   
    | WinSCP Parameters | |
    | --- | --- | 
    | Host name | login.osgconnect.net |
    | Port number | 22 |
    | User name | your osgconnect user name |
    | Password | your osgconnect password |


  3. Press "Login" 

    <img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/winscp_setup.jpg" width="600">
       
  4. Browse to the `opensim_htc/webinar_demo/osg_demo` folder on your local side  
      (Local -> Go To -> Open Directory or use the icon shown below)

  5. Upload the `osg_upload` folder (right click on `osg_upload` -> Upload... -> Upload...)

    <img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/winscp_upload.jpg" width="800">

### 3. Submit jobs

  1. Use an internet browser to go to [https://osgconnect.net/ssh-osg/](https://osgconnect.net/ssh-osg/), enter your OSG username and password. 

    You are now using [SSH](https://en.wikipedia.org/wiki/Secure_Shell) to access the OSG connect submit node. There is software to do this outside a web browser, such as [Putty](http://www.putty.org/), if you prefer. You are now essentially working with the linux terminal on the submit node. If you are not familiar with linux, there are a lot of online resources to help. Look [here](https://www.digitalocean.com/community/tutorials/an-introduction-to-the-linux-terminal) for an overview of using the linux terminal and [here](http://www.tecmint.com/useful-linux-commands-for-newbies/) for common linux commands.


  2. Type `cd osg_upload` then press ENTER
    This changes your current directory to `osg_upload`.

  3. Type `python setup_condor_submit.py` then press ENTER. 
  
    This uses the python scripting language (installed by default on the submit node) to execute the script `setup_condor_submit.py`. This auto-generates a submit file for you and a folder called `results` to contain the results of your jobs when they are finished.

 To check that these file and folder have been created, Type `ls` then ENTER. 

 You can edit the settings in the `setup_condor_submit.py` script to change the number of jobs to submit, the names of the input data and results folder etc. When you are running your own simulations, you will need to modify the submit files to fit your needs. See the following links to help get started: [OSG quick start](https://support.opensciencegrid.org/support/solutions/articles/5000633410-osg-connect-quickstart),[CHTC hello world](http://chtc.cs.wisc.edu/helloworld.shtml), [CHTC submit variations](http://chtc.cs.wisc.edu/submit_variations.shtml),

  4. Type `condor_submit tka_passive_flex_submit.sub` then press ENTER 
  This submits the jobs described in the `tka_passive_flex_submit.sub` to the Open Science Grid. Now sit back, get a cup of coffee and let those jobs run.

  5. Every once in a while check in on your jobs using `condor_q USERNAME`

    When all jobs are finished, the condor_q command will return the following:

    <img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/condor_q_finish.jpg" width="400">

### 4. Download and Analyze results

  1. Use Winscp to download the results folder to your local computer.

    <img src="https://github.com/clnsmith/opensim_htc/blob/master/documentation/wiki/figures/winscp_download.jpg" width="600">

  2. Open and run `opensim_htc/webinar_demo/osg_demo/analysis/unpack_collect_plot_data.m` in MATLAB to unpack the simulation results, read them into MATLAB and Plot the kinematics.
