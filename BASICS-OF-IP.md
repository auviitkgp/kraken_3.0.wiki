**PREREQUISITES**

1.install ros ([ros ](http://wiki.ros.org/hydro/Installation/Ubuntu)) and opencv will be installed with it.

2.install qtcreater  ([qt creater](https://qt-project.org/wiki/Install_Qt_5_on_Ubuntu))

3.create a package and add all the required dependencies.
  one way is adding the dependency in manifest.xml file ex: `<depend package="opencv2"/>`.

4.create a .cpp file in src folder.

5.open the cmakelists.txt using qt creater.


**BASICS OF IP**

1.image processing is processing a given image which may be a photograph or a video frame. The output of image processing may be either an image or a set of characteristics or parameters related to the image.

2.now write the code inside the .cpp file.

**HEADERS**

1.The purpose of a header file is to hold declarations for other files to use.

The following headers need to be included

`#include <iostream>`
`#include <ros/ros.h>`
`#include <opencv/cv.h>`
`#include <opencv/cxcore.h>`
`#include <opencv/highgui.h>`

**NAMESPACE**

1.Name space is a collection of classes.By adding "include namespace cv" we can access all the functions inside the namespace cv which is otherwise possible only by cv::functionname.

**GETTING STARTED**

2.A code that captures the frames and apply gaussian blur is given below.

`#include "cv.h"`
`#include "highgui.h"`

`using namespace cv;`

`int main(int, char**)`
`{`
    `VideoCapture cap(0);`
    `if(!cap.isOpened()) return -1;`//this checks whether the camera is opened or not

    `Mat frame, edges;`
    `for(;;)`
    `{`
        `cap >> frame;`                                          //cap takes each frame from the camera
        `cvtColor(frame, edges, CV_BGR2GRAY);`
        `GaussianBlur(edges, edges, Size(7,7), 1.5, 1.5);`
        `Canny(edges, edges, 0, 30, 3);`
        `imshow("edges", edges);`                       //prints the output image in a new window named edges
        `if(waitKey(30) >= 0) break;`
    `}`
    `return 0;`
`}`

Images or frames are stored in the form of a matrix in the digital world.We use the variable Mat . More ([here](http://docs.opencv.org/doc/tutorials/core/mat_the_basic_image_container/mat_the_basic_image_container.html)) 
 
You can find what the fucntions in the above code do by searching ([here](http://docs.opencv.org/genindex.html)).

There are two types of images  pixel and vector images.

 inRange(inputimage,lowerthresh, upperthresh, outputimage) - it converts the given range to white and rest to black (Binary image).

Contours are lines that seperates the edges.They are stored as vector images.The functions findContours() and DrawContours() are used for finding and printing contours. ([here](http://docs.opencv.org/doc/tutorials/imgproc/shapedescriptors/find_contours/find_contours.html)).

There are functions which draw  required shapes from given contours:

1. BoundingRect()- draws a rectangle bounding the contour.
2. minEnclosingCircle() - draws the smallest circle around the contours.

**TASKS**
 The three tasks are bouy detection,validation gate,and marker detection


### BOUY DETECTION
 We need to hit the balloon of the correct color
The image from the camera is first is converted into the hsv and color thresholding is done.The image is then blurred and the small blobs are removed by using the functions from the blob library.The function findCountours is used for finding the contours and minenclosCircle is used for getting the center and radius of the circle.

### VALIDATION GATE

Two adjacent sides of a rectangle will be given,we need to pass through the centre of the rectangle.
The image is converted into hsv,threshold conditions are applied and blurred.Using the Houghlines function we can get the coordinates of the end points of the Houghline.By applying the boundary condition to the coordinates we can extract the coordinates of the end points,hence we can find the midpoint.

### MARKER DETECTION

We need to detect the rectangular marker in the water and align to it.
The image is converted into hsv,threshold conditions are applied ,clutters are removed.Then using rotatedrect lines are drawn across the marker and the vehicle is aligned accordingly.



