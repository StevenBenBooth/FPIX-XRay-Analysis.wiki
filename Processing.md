Now that the pictures have been loaded and cropped, we begin processing them with the parameters we have selected. The bulk of the python code is there to perform this work.

# Overall process

![Processing steps](https://user-images.githubusercontent.com/62406420/176233784-d5353070-2810-4812-a6be-ffa077889057.png "Processing steps")

## Basic thresholding

For the first step, we use a Gaussian blur and open the image to remove fiber artifacts, as shown below. After this, we 