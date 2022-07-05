Now that the pictures have been loaded and cropped, we begin processing them with the parameters we have selected. This section will give an overview of this process and describe what parameters are used in each step. Each subsection will also describe which files handle each step; one can read into the referenced file for implementation details.

# Overall process

![Processing Overview](https://user-images.githubusercontent.com/62406420/176233784-d5353070-2810-4812-a6be-ffa077889057.png "Processing steps")

The method find_epoxy in process.py identifies the epoxy for an image. It does so in several steps, which are broken into a handful of files.

## Basic thresholding

For the first step, we use a morphological opening, then a Gaussian blur to remove the foam structure and any fine details. This results in an image similar to the following:

![Opened and blurred](https://user-images.githubusercontent.com/62406420/176279386-f15713d7-9ff5-4b00-bc49-7d101811f033.png)

After this step, we perform a simple threshold based on the given epoxy bounds to get a preliminary mask for the epoxy. Once we have this rough mask, we identify the center and radius of the tube, and remove it from the mask. This yields our preliminary mask:

![Preliminary mask](https://user-images.githubusercontent.com/62406420/176284684-3b4df68d-18a4-4330-8078-2f76404a2af0.png)

#### Parameters
* `Epoxy low bound`: the lowest grayscale value that will be identified as epoxy
* `Highlight cutoff`: the highest grayscale value that will be identified as epoxy

All of these actions are performed in find_epoxy.

## Removing fiber
Because the carbon fiber and epoxy appear similar on the X-ray CT scan, we must remove the carbon fiber plates on the top and bottom of our mask.
We do so by identifying the top edge of the top layer of carbon foam, and the bottom edge of the bottom layer. Using these, we remove the carbon foam from the mask according to the carbon foam thickness parameter. The output now looks something like this:

![removed fiber](https://user-images.githubusercontent.com/62406420/176303061-de74136c-64eb-43ee-9ea6-f30708cc88bb.png)

#### Parameters
* `CF top bound`: a pixel position just below the lowest part of the top edge. Indexing follows image conventions, so 0 is the top of the image, and the index increases as one goes down the image. The program will search for the top edge between the top of the image and this index.
* `CF bottom bound`: a pixel position that just above the highest part of the bottom edge. The program will search for the bottom edge between this index and the bottom of the image.
* `CF thickness`: the number of pixels that will be removed, both below the identified top edge and above the identified bottom edge.

The following image gives a representation of the program identifying the fiber layers. The top horizontal blue line is represents `CF top bound`, and the bottom represents `CF bottom bound`. The thin green curves represent the identified top and bottom contours of the carbon fiber. 

![CF finding example](https://user-images.githubusercontent.com/62406420/177419650-311d3912-7b9b-424d-bd6c-54924501638a.png)

Note that there are holes in the top and bottom lime contours where the program has not identified the carbon fiber as epoxy (i.e., where it is not red). This is because the program only searches for epoxy above the top line and below the bottom line. Without this, the program could incorrectly identify epoxy as part of the external carbon fiber layer (or identify some of the bottom carbon fiber layer as part of the top, etc.).



This task is handled by remove_fiber in fiber_processing.py.

## Tube interpolation

The last step for identifying the epoxy layer is to classify the bright white highlights around the tube as epoxy or air. Because of the density of the stainless tubing, there are unavoidable bright patches around the tube. We threshold the image, classifying any pixels whiter than the highlight threshold value as "highlight". We interpret the bright section around the tube by considering the proportion of highlight and identified epoxy in a number of "pizza slices" around the tube. 