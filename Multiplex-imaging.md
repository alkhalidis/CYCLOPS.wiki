### Cycler setup:

1. Switch on the PC and the microscope. 
2. Connect the cycler to the PC using the USB-A cable, then connect the power cable to a power source and switch it on.
3. To fill the tubes and test the pumps, place the inlet tube of each pump in the flask containing its corresponding buffer, and place the outlet tube in the waste container. For the waste pump, both tubes are placed in the waste container.
4. Open the NIS software and wait for it to fully load.
5. Go to “Macro” drop down menu, select “run macro from file”
6. Select 	“Pump Control software”, a window will open with Pump 1 automatically selected. Wait for “Connected!” to appear.
7. To fill the cycler tubes, click “start”. This will start the first pump. Allow the buffer to completely fill the tube.
8. Once the buffer starts dripping into the waste container, wait for 10s then click stop.
9. Repeat steps 7 and 8 for the other two buffer pumps by selecting them from the drop-down menu, one at a time.
> Tip: You can also check that the waste pump is working by selecting it form the drop-down menu. Ensure that the inlet tube is not submerged in buffer, click start, allow it to tun for a few seconds then click stop.

Congratulations! You have successfully set up the cycler.

### Stage setup

<img width="1049" height="592" alt="CYCLOPS_setup" src="https://github.com/user-attachments/assets/0d42799a-d51c-4cdc-9511-f95fc8c8bea4" />

1.	Thoroughly clean the coverslip bed. Any dust, water or grease will prevent proper adhesion of the adhesive gasket, allowing buffer to seep onto the microscope.

<img width="612" height="428" alt="Insert" src="https://github.com/user-attachments/assets/40cceb73-d196-4891-b342-bdc577e51637" />

2.	Remove the ‘window’ side of the adhesive gasket cover. This will allow holding the exposed gasket without tampering with the adhesive layer.
<img width="514" height="234" alt="gasket" src="https://github.com/user-attachments/assets/4338d572-5362-49f7-98eb-48bfee583b47" />

3.	Apply the gasket to the coverslip bed. Apply pressure to all sides of the gasket repeatedly till it is completely sealed. 
<img width="723" height="530" alt="insertplus gasket" src="https://github.com/user-attachments/assets/c3c721cf-1353-400e-83b9-2cada36cc265" />

4.	Remove the ‘windowless’ side of the gasket cover by gently flicking out one of its corners. 
> Tip 1: make sure not to damage the gasket corners when removing the cover

> Tip 2: if the gasket comes off when removing the cover, remove the gasket completely and apply a fresh one. This could be due to remnants of grease from the previous experiment.

5.	Dry the back of the coverslip thoroughly. Any liquid will prevent proper adhesion to the gasket. 
6.	Place the coverslip on the gasket mounted in the coverslip bed. Apply pressure to all sides of the coverslip repeatedly till it is completely sealed to the gasket.
<img width="750" height="500" alt="stage with sample" src="https://github.com/user-attachments/assets/8523deb4-59cb-47be-888a-3db5b439e182" />

7.	Invert the stage insert and apply grease to all adhesion points to seal the coverslip-gasket-insert trio together.

>Tip: Be careful not to apply grease in the imaging area of the coverslip. This will prevent the sample form being imaged and may stick to the objective.

>Tip 2: Be quick so that the sample is not left dry for longer than needed, but do not rush as ensuring proper adhesion will save a lot of pain in the long run.

<img width="500" height="225" alt="greese" src="https://github.com/user-attachments/assets/f369b8a9-862b-42dc-a60a-5fcc06e29513" />

8.	Invert the stage insert back and apply rendering buffer with no secondary oligo to the sample (hoechst), filling the coverslip chamber (~2ml). Let the stage sit for 5min on a paper towel to ensure no leaking is present.
9.	Remove the filled outlet tubes from the waste container and connect each outlet tube of the cycler to one of the inlets on the stage insert.
10.	Set the microscope objective to its lowest limit.
11.	Place the insert on the microscope stage and secure it in place using Bostik Blu Tack (placement shown in blue in the photo below).
 
>Tip: It is important to ensure that stability of the insert to minimise movement during cyclic imaging, reducing image registration correction downstream.

<img width="858" height="502" alt="sample_on_stage" src="https://github.com/user-attachments/assets/d41dc74a-236a-4faf-bd60-e5d4fe2e51ac" />


### Cyclic imaging:
1.	When multiplex-imaging for the first time, download the [CYCLOPS_JOB.bin](https://github.com/alkhalidis/CYCLOPS/blob/main/Cyclic%20Imaging/CYCLOPS_JOB.bin) script and add it to the JOBS directory of the NIS system.
2.	With the coverslip-mounted stage secure on the microscope, run the [2_PreImage.mac](https://github.com/alkhalidis/CYCLOPS/blob/main/Cyclic%20Imaging/2_PreImage.mac) from the 'Macros' menu. This would have been downloaded during [Software installation](https://github.com/alkhalidis/CYCLOPS/wiki/Fluidics-system-set-up#software-installation). At the rendering stage, add rending buffer containing hoechst only, without secondary oligos. This will aloow you to visualise the tissue in the next step to focus the objective.
3.	Once the macro run is complete, ensure the objective is in the centre of the coverslip, then slowly move the objective towards the coverslip till it focusses on the tissue, being careful not to hit the coverslip or the grease surrounding it. You can monitor this either on the screen or down the eye-piece.
4.	Once manually focused, click ‘find perfect focus’ in the NIS software. This will allow the microscope to calculate the distance between the objective and the coverslip, switching the PFS function and maintaining focus throughout imaging.
5.	Switch on the DAPI channel so you can see the tissue down the eye-piece
6.	In the JOBS menu of the NIS system, double click on the “CYCLOPS_JOB” script. This will activate it and allow you to go through all the steps to set the following:
      * Select the microscope lasers imaging parameters
      * Specify the number of cycles required
      * Specify the number of Z stacks required
      * Register the upper left and bottom right corners of the tissue for the overview image
7. Click start. The microscope will first produce an overview image. 
8. Select the polygon tool, then on the overview image produced draw regions of interest (ROIs). 

> Tip: ROIs will be numbered sequentially and can be renamed by right-clicking on them. Alternatively, a screenshot of the ROIs can be taken and the ROIs renamed downstream after image acquisition. 

9.	Once all the ROIs are drawn, go back to the JOBs screen and click “Continue”.
10.	The “PreImage.mac” macro will start:
      * Withdraw liquid
      * Add rendering buffer
      * Wait for 60s
      * Withdraw liquid
      * Wait for 5min – this is the incubation step for the secondary oligo, where 1ml of the rendering buffer containing secondary oligo mix and nuclear stain should be added using a pipette.
      * Withdraw liquid 
      * Wash twice with rendering buffer, 1min each
      * Add Buffer4 
      * Image 	
11.	Once all ROIs have been imaged, the “PostImage.mac” macro will automatically start:
      * Withdraw liquid
      * Add stripping buffer 3x, 3min each.
      * Wash 2x with rendering mix
      * Add buffer4
      * Wait for user to start next cycle
12.	Click “Continue”. This will start the next cycle, repeating steps 10 and 11 till all cycles specified in the JOBS have completed
13.	Once all cycles are completed, the images will be saved by ROIs.
14.	(optional) Open each ROI in the NIS system, apply maximum intensity projection on Z, then stitch using “blending” on the MIP image. Both these options can be found in the “Processing” drop down menu in the “Image” tab. Save the MIP stitched images for pre-processing in ImageJ.

 