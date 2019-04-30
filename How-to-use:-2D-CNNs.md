We implemented 2D CNN (Resnet/U-net/Highwaynet/Densenet)-based segmentation programs. The original program is as follows:

	- https://github.com/tbullmann/imagetranslation-tensorflow

#### Requirements. 
1.	one-page ground truth with 512 x 512 xy-pixels.
2.	Six min training period with a NVIDIA-GPU card (in the case of GTX1070).

The VAST Lite is recommended for the ground truth generation (https://software.rc.fas.harvard.edu/lichtman/vast/ ).


#### Procedure:
1.	Select Segmentation → 2D DNN in the pulldown menu. A dialog that has the two tabs appears: training and inference.
2.	Select the training tab and specify parameters:
	- Image Folder:	Folder containing EM images (tiff/png images).
	- Segmentation Folder: Folder containing ground truth segmentation (tiff/png images).
	- Checkpoint folder: The CNN model will be stored.
	- Generator:	"unet", "resnet", "highwaynet", "densenet"
	- Loss function:"hinge", "square", "softmax", "approx", "dice", "logistic"
	- Augmentation:	{fliplr  ,flipud, transpose} 
	- Maximal epochs
	- Display Frequency
	- Save Parameters
	- Load Parameters
3. Execute training. The default parameters target a sample EM image "[UNI-EM]/data/DNN_ground_truth/49.png" and segmentation image "[UNI-EM]/data/DNN_training_images/49.png".
4. Select Segmentation → Tensorboard to inspect the progression of training. It took 5 min for the training of sample data by use of NVIDIA GeForce GTX 1070.
5. The console window shows the end of training as "saving model".
6. Confirm the connectivity file "model-XXXXX.data-XXXXX-of-XXXXX" (800 MB) in the checkpoint folder. 
9. Select Segmentation → 2D DNN, and set the parameters of the inference tab.
	- Image Folder:	Folder containing EM images (tiff/png images).
   	- Output Segmentation Folder 
	- Checkpoint 
10. Execute inference.
11. Check that the inference results are stored in the Output Segmentation Folder (Dojo_Standalone/data/DNN_segmentation by default).

<BR>
<p align="center">
  <img src="Images/_2DNN.png" alt="2D DNN" width="800">
</p>
<BR>
