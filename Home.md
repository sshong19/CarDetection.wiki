Senior Design Mini project Report
19th September 2018
By : Priyal Verma and Kevin Hong

# GOALS
1. Installing the OS.
2. Setting up an SSH server to communicate with the pi.
3. Writing code for the vehicle detection utilizing pre-existing algorithms.
4. Testing and observing results 

# PART I - HARDWARE: SETTING UP THE PI
We began the project by setting up the pi camera module. We installed the OS- Raspbian on the micro SD card for the pi. 

# PART II - SOFTWARE: WRITING CODE FOR VEHICLE DETECTION	
We used the python virtual environment to run our algorithm using the following dependencies: Python3, OpenCV and numpy. Our script required 4 input arguments- an input image, the YOLO config file, pre-trained YOLO weights, and a text file containing the class names for each object. We also tried to remove overlapping detections by using Non-max suppression.

## a) How do you think the system performance could be improved?
If we obtain our own custom weights and configurations and train our own model by taking pictures of cars using the pi from the location where it is set up, we could build a more efficient algorithm for vehicle detection. Because we used pre-trained weights for our algorithm, we could detect a lot more objects apart from cars, such as people, dogs, stop signs, etc. Our model is trained on the COCO dataset (common objects in context) from Microsoft, and is capable of detecting a total of 80 objects. Given more time, we could optimize our algorithm to detect only the objects of our interest, which would be different kinds of vehicles, making it faster and more accurate. 

## b)  Why we chose YOLO as our algorithm for object detection?
We chose the pre trained YOLO model with OpenCV as our algorithm because it produced the least amount of false negatives during our testing phase. During our research, we found that YOLO is one of the fastest algorithms for object detection since it looks at the image being processed only once, runs it through the neural network and detects objects. We tried other algorithms too, which were either too slow or produced multiple false negatives. One such algorithm was real-time motion detection which detected motion based on the change in pixel ratios. We had to keep our camera very still to implement this and even a slight movement would produce false detections. 

# RESULTS
We were able to establish the following goals:
1. Our pi boots and runs the vehicle-detection program by itself. It takes images every 30 seconds and then processes each image using our algorithm to make detections. 
2. The program also outputs a text files with the timestamp, number of detections and type of detections. 

