Now that the pictures have been loaded and cropped, we begin processing them with the parameters we have selected. The bulk of the python code is there to perform this work.

# Overall process

![Processing Overview](https://user-images.githubusercontent.com/62406420/176233784-d5353070-2810-4812-a6be-ffa077889057.png "Processing steps")

The method find_epoxy in process.py identifies the epoxy for an image. It does so in several steps, which are broken into a handful of files.

## Basic thresholding

For the first step, we use a morphological opening, then a Gaussian blur to remove the foam structure and any fine details. This results in an image similar to the following:

![Opened and blurred](https://user-images.githubusercontent.com/62406420/176279386-f15713d7-9ff5-4b00-bc49-7d101811f033.png)

After this step, we perform a simple threshold based on the epoxy low and high bounds to get a preliminary mask for the epoxy. Once we have this rough mask, we identify the center and radius of the tube, and remove it from the mask. This yields our preliminary mask:

![Preliminary mask](https://user-images.githubusercontent.com/62406420/176284684-3b4df68d-18a4-4330-8078-2f76404a2af0.png)

All of these actions are performed in find_epoxy.

## Removing fiber
Because the carbon fiber and epoxy appear similar on the X-ray CT scan, we must remove the carbon fiber plates on the top and bottom of our mask.
We do so according to the bounds and carbon foam thickness parameters set by the user. The method finds the top edge of the top layer of carbon foam, and the bottom edge of the bottom layer. Using these, it removes the carbon foam from the mask according to the carbon foam thickness parameter. The epoxy identified after this step is nearly the final product:

![removed fiber](https://user-images.githubusercontent.com/62406420/176303061-de74136c-64eb-43ee-9ea6-f30708cc88bb.png)

This task is handled by remove_fiber in fiber_processing.py. 

## Tube interpolation