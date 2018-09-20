Senior Design Mini project Report
19th September 2018
By : Priyal Verma and Soon Sung Hong

# GOALS
1. Installing the OS.
2. Setting up an SSH server to communicate with the pi.
3. Writing code for the vehicle detection utilizing pre-existing algorithms.
4. Testing and observing results 
5. Making the script start on boot

# DESIGN ARCHITECTURE
![](https://s3.amazonaws.com/filestoragesoon/architecture.png)
# PART I - HARDWARE: SETTING UP THE PI
We began the project by setting up the pi camera module. We installed the OS- Raspbian stretch lite on the micro SD card for the pi. Given that the desktop GUI would take up a lot of memory, we worked on a headless Raspberry Pi which you could access the pi via wifi or ethernet connection.

# PART II - SOFTWARE: WRITING CODE FOR VEHICLE DETECTION	
We used the python virtual environment to run our algorithm using the following dependencies: Python3, OpenCV and numpy. Our script required 4 input arguments- an input image, the YOLO config file, pre-trained YOLO weights, and a text file containing the class names for each object. We also tried to remove overlapping detections by using Non-max suppression.

## a) How do you think the system performance could be improved?
If we obtain our own custom weights and configurations and train our own model by taking pictures of cars using the pi from the location where it is set up, we could build a more efficient algorithm for vehicle detection. Because we used pre-trained weights for our algorithm, we could detect a lot more objects apart from cars, such as people, dogs, stop signs, etc. Our model is trained on the COCO dataset (common objects in context) from Microsoft, and is capable of detecting a total of 80 objects. Given more time, we could optimize our algorithm to detect only the objects of our interest, which would be different kinds of vehicles, making it faster and more accurate. This could have been done by collecting vehicle images from the spot of interest, training the images on a separate GPU server, and obtaining the custom trained weights for our neural network. If only one label was trained, then the calculation could have been done on less complex weights and smaller number of layers in the neural network.  

Given more understanding of image processing and how cv2 or picamera modules work, we could have utilized motion or optical flow detection which would have had less cpu and memory consumption. We have implemented both algorithms; however, there were a lot of false positives due to a lot of objects that are similar in pixel size with the car. In the motion detection algorithm, it takes the first frame and applies grayscale filter and gaussian blur to take the difference between the next frame where moving objects show. Then it takes the contour of the object by looking at the difference between the frames and add it to the count if the area of the contour is big enough. Tuning the threshold and minimum contour size was the most challenging part of this algorithm. 

## b)  Why we chose YOLO as our algorithm for object detection?
We chose the pre trained YOLO model with OpenCV as our algorithm because it produced the least amount of false positives during our testing phase. It was the best algorithm that could differentiate amongst other objects. During our research, we found that YOLO is one of the fastest algorithms for object detection since it looks at the image being processed only once, runs it through the neural network and detects objects. We tried other algorithms too, which were either too slow or produced multiple false positives. One such algorithm was real-time motion detection which detected motion based on the change in pixel ratios. We had to keep our camera very still to implement this and even a slight movement would produce false detections. 

# RESULTS
We were able to establish the following goals:
1. Our pi boots and runs the vehicle-detection program by itself. It takes images every 30 seconds and then processes each image using our algorithm to make detections. 
2. The program also outputs a text files with the timestamp, number of detections and type of detections. 

### [PLOT] Number of Cars vs. Time (s)
![](https://s3.amazonaws.com/filestoragesoon/result.png)