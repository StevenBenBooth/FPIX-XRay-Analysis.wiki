There are a handful of statistics recorded by the program. The main focus of these statistics is to quantify epoxy distribution around and along the tube. Distribution around the tube is useful for determining how centered the needle was during dispensing, while distribution along the tube is useful for determining if the dispense rate was consistent along the tube.

### General results

The most general output of the program is a folder of images with identified epoxy and a gif of the identified epoxy throughout the sample. The gif is convenient for qualitatively checking the quality of the epoxy deposition (and identification). The program also outputs a text file containing coverage information. The first number in this file simply gives what proportion of the tube is covered with epoxy.

### Angular distribution

Distribution around the tube is computed from the tube interpolation results. For every cross-section slice along the tube, we record which "pizza crust" regions were identified as epoxy (and which were air). After saving all these values for the tube, we can compute what proportion of the total tube is covered, and also the proportion of coverage for each crust slice along the tube. It is from these values that we compute total coverage (total coverage = number of crust regions identified as epoxy / total crust region count). We also create a heatmap to summarize the angular distribution: 

![Heatmap](https://user-images.githubusercontent.com/62406420/177590124-1f60e24a-3923-4562-ba1e-14894fb1a645.png)

![Legend](https://user-images.githubusercontent.com/62406420/177592167-c1adc35d-90b6-476b-bd6b-d396ef1f6937.png)


The color of each angular section on the heatmap represents the corresponding crust piece's coverage proportion. Saturated yellow colors are closer to 1, and saturated blue colors are closer to 0. On this sample, we see that there was poor coverage on the left side, and very poor coverage on the right side.

### Distribution along tube

Currently, the program does not save statistics for distribution along the tube, but one could do so by using the unused `area_stats` in process.py. For statistics along the tube, we save the number of pixels of epoxy for each slice. We haven't made much use of this, but one thing you can check with this is how consistently the epoxy is dispensed. One way of doing so is to compare the epoxy pixels at each slice to the amount one would expect if the epoxy were dispensed evenly along the whole tube. This could be represented in a plot similar to the following:

![Distribution plot](https://user-images.githubusercontent.com/62406420/177604139-53bddd5d-33a9-472b-b722-77871d004feb.png)

This plot shows that the epoxy deposition rate decreased (or increased, depending on which direction the needle was moving) considerably during the deposition of this sample.