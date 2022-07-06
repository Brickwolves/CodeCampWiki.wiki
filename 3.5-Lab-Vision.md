![OpenCV Logo](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/opencv_logo.png)
<br></br>
So you want to learn some computer vision, huh? You've come to the right place. Meet [EasyOpenCV](https://github.com/OpenFTC/EasyOpenCV). This library is your swiss army knife into computer vision tasks. It provides you a real-time optimized Computer Vision library, tools, and hardware. (In other words, other people do the heavy lifting for us and condense all their code into a single _library_ for us to use. We have access to a whole bunch of new methods now. Okay, but before we dive head in to this, we must learn some background on how images work.
<br></br><br></br>



## The Form of an Image
Images are composed of pixels. Well what are pixels? You might know that when you zoom into an image, the image starts to get really blurry and what we call "**pixelated**". You'll notice there are thousands of little multicolored squares all squished together. These are **pixels**. In fact, an image is really just a grid of pixels.
<br></br><br></br>
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/pixels.gif" width=600 height=500>
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/smiley_grid.PNG" width=500 height=500>

Images can be seen as a grid of pixels. Take a look at the map image above. When you zoom out it looks like a map. But when you zoom in you'll see differently shaded squares, (a.k.a. pixels). Well how do we tell the computer how dark or bright we should color a pixel? Well computers don't understand 'white', 'grey,' or 'black'. Instead they understand numbers! Conventionally with black and white images, we use any number from 0 -> 255 to designate how bright something is, where 0 is pure black, and 255 is pure white. It's important to note that grids aren't coordinate planes. A grid's first element of it's first row is at index (0, 0), whereas it's last element is at (rows - 1, columns - 1). (See how the first element of a grid isn't (1, 1); rather, it is (0, 0). Does this remind you of arrays? It should!)
<br></br>**IMPORTANT:** While grid indexes may look like regular points on a coordinate plane, THEY ARE NOT! We are not supplying an (x, y) point. Instead we are supplying a (row, col), where rows increase downwards, and columns increase towards the right.
<br></br>
<br></br>
**For example** what is the map image's pixel value at **indexes** (0, 0)? In other words what color is the pixel in the 1st row and 1st column.
<br></br> It's 170. If our color range is from 0 -> 255, where black is at 0, and white is at 255, then what kind of color will be displayed by 170?
<br></br> Well the midway point between pure black and white is 127.5 (this is 255 divided by 2). 127.5 will display pure grey. Since 170 is a bit bigger than 127.5, our pixel will be a light grey. Take a look at the pixels above, does it check out? YES!
<br></br><br></br>
What will the color be of the map image's pixel at indexes (2, 4). In other words what color is the pixel in the 2nd row and the 5th column?
<br></br>
It is black! We know this because the pixel value is 0. If you look at the pixelated image you can see we're correct!
<br></br><br></br>
Now images can also be interpreted as coordinate grids as well. You can reference pixels like (x, y) points. It's important to note however that the y-coordinate still increases DOWNWARD. The index system (x, y) is interchangeable with (col, row). What will the color be of the 1st image's pixel at COORDINATES (2, 4). In other words what color is the pixel in the 2nd column and the 5th row?
<br></br>
It is a darker grey! We know this because the pixel value is 119, which is a little bit less than pure grey. If you look at the pixelated image you can see we're correct!
<br></br><br></br>
## Colored Images
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/rgb_pixels.jpg" width=700 height=500></img>
<br></br>
Colored images work a bit differently than black and white. Instead of each pixel having a single brightness value, each pixel in a colored image has three values, each ranging from 0-255. For example, the most common **COLOR SPACE** used for your phones, TVs, laptops, etc, is called RGB. This is short for RED, GREEN, BLUE. If you've ever looked really closely at a television screen, you'll begin to see little bands of red, green, and blue, that compose your favorite scenes of Avengers Endgame and Star Wars. (What else would you watch?) Here is a geometric design of the RGB colorspace:

<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/rgb_cube.png" width=700 height=500></img>
<br></br>
* Say you wanted to make the color red? The RGB value for pure red is: (255, 0, 0).
* Say you wanted to make the color green? The RGB value for pure green is: (0, 255, 0).
* Say you wanted to make the color blue? The RGB value for pure blue is: (0, 0, 255).

What if you wanted to make purple? Take a shot at writing the RGB value for purple!
Check if you're answer is close over here: 
[RGB Color Picker](https://www.google.com/search?q=rgb+color+picker&oq=rgb+color+picker&aqs=chrome..69i57j35i39l2j0i67i433j0i433j0i67l2j69i60.3514j0j7&sourceid=chrome&ie=UTF-8)
<br></br>
<br></br>
There are a lot more ways to represent images. In fact there are other color spaces called HSV, or YCrCb that account for different factors in each pixel such as brightness and intensity. But we won't get to those now. You can read up more on them here: 
<br></br>
* [YCrCb](https://en.wikipedia.org/wiki/YCbCr)
* [HSV](https://en.wikipedia.org/wiki/HSL_and_HSV)
* [Color Spaces & Uses](https://en.wikipedia.org/wiki/List_of_color_spaces_and_their_uses)

And if you're curious as to why each color only ranges from 0-255, see [here](https://stackoverflow.com/questions/20486700/why-do-we-always-divide-rgb-values-by-255)



Let's hop into Android Studio now and see how OpenCV implements images.



## OpenCvPipelines

When you open up Android Studio, navigate to Lab3 > Vision > DetectionPipeline.java. It should look like this to start out:

```Java
public class DetectionPipeline extends OpenCvPipeline {
    @Override
    public Mat processFrame(Mat input) {

        /*

                 Y O U R   C O D E   H E R E

                                                   */

        return null;
    }
}
```
Like any class, we define our class name, and then within the body of the class we can include methods. Our class is called "DetectionPipeline," and, interestingly, it is a child of the `OpenCVPipeline` class. _If you would like you can take a look at the OpenCVPipeline class by doing the following:_
<br></br>
Right Click where it says "OpenCVPipeline" on line 6 > Hover over "Go To" > Click "Declarations or Usages."

You're probably wondering _what is an `OpenCVPipeline`?_ Well when you create a camera, we get a stream of images. OpenCV saves each image into what's called a `Mat`. A `Mat` is short for matrix which is basically a mathematical term for a grid. Upon initialization, a camera receives `Mat`, frame by frame. We can basically **set** the camera to have an `OpenCVPipeline` for the frames to get routed through. Our frames would then get processed with our `OpenCVPipeline`. Every `OpenCVPipeline` **MUST** have a `processFrame()` method otherwise you'd get a lot of problems. What's the parameter of `processFrame()`? What's the return-type of the `processFrame()` method? Does this make sense? Totally! An image gets routed through our pipeline as a parameter of type `Mat`, then we can modify it etc, and then return another image of type `Mat` that will be displayed to the phone. Currently, it just returns `null` which means "nothing". We want to be able to see our camera feed, so let's just return the image that was inputted into the pipeline.
```Java
public class DetectionPipeline extends OpenCvPipeline {
    @Override
    public Mat processFrame(Mat input) {

        return input;
    }
}
```
Awesome. We now have a functional pipeline. Now we need to initialize our camera. I created a wrapper-class for you to use since a lot of the configuration is boilerplate code. Read over the `Camera` class and figure out what the constructor needs. Then read through the comments to get a rough idea of how the camera configuration works.

```Java
public class Camera {

    private OpenCvCamera webcam;

    public Camera(String id, OpenCvPipeline pipeline){

        // If we enabled display, add the cameraMonitorViewId to the creation of our webcam
        int cameraMonitorViewId = hardwareMap.appContext.getResources().getIdentifier("cameraMonitorViewId", "id", hardwareMap.appContext.getPackageName());
        webcam = OpenCvCameraFactory.getInstance().createWebcam(hardwareMap.get(WebcamName.class, id), cameraMonitorViewId);

        // Start streaming images 
        webcam.openCameraDeviceAsync(() -> webcam.startStreaming(432, 240, OpenCvCameraRotation.UPRIGHT));

        // Route our images through the pipeline
        webcam.setPipeline(pipeline);
    }
}
```
Our `Camera` class constructor takes two parameters, a `String id`, and an `OpenCvPipeline`. But what is the `id`? If you check your phone configuration, you'll see a webcam pop up with a "Device Name". Currently, it should be set to "Camera". You could technically change it in the config but let's keep things simple for now. It works just the same as all the DcMotors and Servos that we've initialized. Seems simple enough. Let's go into our Mecanum class and declare and initialize a new `Camera`.
<br></br>
_Note: Your Mecanum code will look different than mine because we're all at different stages in writing our class. This is just an example._

```Java
public class Mecanum {

   // Camera declaration and pipeline initialization
   public Camera cam;
   private VisionPipeline visionPipeline = new VisionPipeline();
   ...
```

Let's modify our `initRobot()` method to initialize our `Camera` attribute.

```Java
   public void initRobot() {
      
      // Initialize hardware
      initMotors();
      imu      = new IMU("imu");
      cam      = new Camera("Camera", visionPipeline);

      multTelemetry.addData("Status", "Initialized");
      multTelemetry.update();
   }

```

Ready? Let's upload to the robot now and follow the instructions to see your camera stream.
* Go into OpModes with a Mecanum object initialized (for example your LinearAuto)
* Press INIT
* Tap the three dots in the upper right corner of your phone
* In the panel, select "Camera Stream"
* Tap the image display to see the image change (it's not a continuous camera feed)
* If you wish to quit the camera stream, press the three dots and select "Camera Stream" again.

<br></br>
**Note: You cannot see your camera stream AFTER you press play.**

## Otsu Thresholding

We will be learning to complete object detection using colors! In Ultimate Goal, it's extremely important to be able to target the blue goal as it allowed auto-aiming. Additionally, one could use ring detection in order to be able to automate ring retrieval. The advantages and possibilities of vision code are limitless. We'll be learning a computer vision technique called Otsu-Thresholding.
<br></br>
![Otsu Thresholding](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/osu-thresholded.png)
<br></br>
Otsu-thresholding is a technique by which we check whether each pixel in an image is within a specified color range. Say we have these coins up above. We know these coins are extremely similar in color. It looks like they all are silverish grey, meaning they should all have a similar RGB value. What if we made a lower RGB threshold, and an upper RGB threshold specifying our color bounds. In other words, we only want pixels that lie within that RGB range. Well RGB entails three values, how does that work? Say our coins are of color (75, 75, 75). I'm going to take a guess and say that we should make our lower and upper bounds (60, 60, 60), and (95, 95, 95) respectively. Okay now that we have our thresholds, let's go through every pixel, and make sure each channel (R, G, and B) fits within this threshold. If it doesn't, let's make the pixel black. If it does, let's make the pixel white. By the end of our thresholding, we will receive a black and white image just like the second image above, outlining each coin. I cannot understate the importance of being able to finely tune your threshold values. You'll notice different color spaces like HSV or YCrCb, are more complex than a simple RGB scheme, but they will certainly make your life a lot easier when tuning for specific colors like blue or red. For example, instead of tuning for red, green, and blue, you could tune for a specific hue, how intense that color is, and then finally your margin for darkness or brightness. Being able to eliminate noise and boil your image down to your target is EXTREMELY IMPORTANT! There are lots and lots of techniques for thresholding which I will list down below. Please check these out on docs.opencv.org if you wish to finely tune your vision code!
* [Gaussian Blur](https://en.wikipedia.org/wiki/Gaussian_blur#:~:text=In%20image%20processing%2C%20a%20Gaussian,image%20noise%20and%20reduce%20detail.): Blurs the image and eliminates noise
* [Erosion & Dilation](https://docs.opencv.org/3.4/db/df6/tutorial_erosion_dilatation.html)
* [Converting Images to other Color Spaces](https://www.geeksforgeeks.org/java-converting-image-grayscale-using-cvtcolor/)
* * Color Conversion codes [here](https://docs.opencv.org/3.4/d8/d01/group__imgproc__color__conversions.html)
<br></br>
<br></br>
```Java
// Make static integers for each HSV channel in your Dash_Vision file
// Make a modifiedBlue Mat
// explain the inRange() method
// write the code here basically
// why we use input.copyTo(output);
```
## Contours
Okay, onto the very cool part now. You've probably been wondering how to retrieve an object from your thresholded image. OpenCV has a datatype called MatOfPoint. This isn't an image, however. It's a datatype that contains a matrix of points (get it? Mat of Point?). These will be the outlining features of our object. How do we get the outlines of our object? We will use an OpenCV method called `findContours()` that will populate a list of these MatOfPoint datatypes. By the end, we will have a whole list of contours, where each contour is a whole matrix of little points that connect to form the outline of our object. Please read these articles here to understand how to go about this process:
* [What is a contour?](https://docs.opencv.org/3.4/d4/d73/tutorial_py_contours_begin.html)
* [What is a hierarchy?](https://docs.opencv.org/master/d9/d8b/tutorial_py_contours_hierarchy.html)
<br></br>
<br></br>
Here's how one might go about generating a list of their contours from a thresholded image:
```Java
// Make sure you initialize a List<MatOfPoint> contours = new ArrayList<>(); in your DetectionPipeline attributes
// Make sure you initialize a Mat hierarchy = new Mat(); in your Detection Pipeline attributes
// Make sure you have a Scalar variable called green

// Make contours a clean array list so that findContours() can populate it properly
contours = new ArrayList<>();

// If you don't know what RETR_TREE, or CHAIN_APPROX_SIMPLE does, please read back through the articles I listed.
findContours(modifiedBlue, contours, hierarchy, RETR_TREE, CHAIN_APPROX_SIMPLE);

// Iterate through list and draw each contour onto our display image
for (int cnt_index=0; cnt_index < contours.size(); cnt_index++){
    drawContours(output, contours, cnt_index, green, 2);
}

```


## Bounding Rects
Contours are pretty amazing aren't they? The issue is they're pretty complex to break down if, say, we wanted to find the center of our largest contour. Let's simplify the task greatly by generating bounding rectangles for each contour.

The `boundingRect()` method takes in a MatOfPoint as a parameter (so our contour) and returns a Rect. Let's iterate through our contour list to generate a List of Rects. We can then draw these rectangles onto our output using `rectangle()` method.

```Java
// Make sure you initialize a List<MatOfPoint> contours = new ArrayList<>(); in your DetectionPipeline attributes
// Make sure you initialize a Mat hierarchy = new Mat(); in your Detection Pipeline attributes
// Make sure you have a Scalar variable called green

// Make contours a clean array list so that findContours() can populate it properly
contours = new ArrayList<>();

// If you don't know what RETR_TREE, or CHAIN_APPROX_SIMPLE does, please read back through the articles I listed.
findContours(modifiedBlue, contours, hierarchy, RETR_TREE, CHAIN_APPROX_SIMPLE);

List<Rect> rects = new ArrayList<>();

// Iterate through list and draw each contour onto our display image, also create bounding rects
for (int cnt_index=0; cnt_index < contours.size(); cnt_index++){
    // Draw the contour
    drawContours(output, contours, cnt_index, green, 2);

    // Adding bounding rect to rects
    Rect rect = boundingRect(contours.get(cnt_index));
    rects.append(rect);

    // Draw bounding rect onto output
    rectangle(output, rect, blue, 2);
}

```


## VisionUtils

Assuming you've properly tuned your thresholds to your object, and that you correctly create contours and bounding rectangles, you might still have issues. What if there's another object in the room that has that exact same color? Here's where some heuristic algorithms come into play. I've already made a VisionUtils class that will provide methods such as sortNRectsByMinOption(). 

```Java
import org.opencv.core.MatOfPoint;
import org.opencv.core.Rect;

import java.util.ArrayList;
import java.util.List;

import static org.opencv.imgproc.Imgproc.boundingRect;
import static org.opencv.imgproc.Imgproc.contourArea;

public class VisionUtils {

    public static double IMG_WIDTH = 432;
    public static double IMG_HEIGHT = 240;
    public static final double X_FOV = 72;
    public static final double Y_FOV = 43;
    public static final double CAMERA_HEIGHT = 0.19;
    public static final double BACK_WEBCAM_HEIGHT = 0.19;

    // Note: All measurements in CM

    public static enum RECT_OPTION {
        AREA, WIDTH, HEIGHT, X, Y
    }
    public static enum AXES {
        X, Y
    }

    public static double pixels2Degrees(double pixels, AXES axe) {
        return (axe == AXES.X) ? pixels * (X_FOV / IMG_WIDTH) : pixels * (Y_FOV / IMG_HEIGHT);
    }

    public static int getMaxIndex(List<Rect> rects, RECT_OPTION option){
        int alpha_index = 0;
        double max = Integer.MIN_VALUE;
        double cur = 0;
        for (int i=0; i < rects.size(); i++){

            switch (option){
                case X:
                    cur = rects.get(i).x;
                    break;

                case Y:
                    cur = rects.get(i).y;
                    break;

                case WIDTH:
                    cur = rects.get(i).width;
                    break;

                case HEIGHT:
                    cur = rects.get(i).height;
                    break;

                case AREA:
                    cur = rects.get(i).width * rects.get(i).height;
                    break;

            }
            if (cur > max) {
                max = cur;
                alpha_index = i;
            }
        }
        return alpha_index;
    }

    public static int getMinIndex(List<Rect> rects, RECT_OPTION option){
        int beta_index = 0;
        double min = Integer.MAX_VALUE;
        double cur = 0;
        for (int i=0; i < rects.size(); i++){

            switch (option){
                case X:
                    cur = rects.get(i).x;
                    break;

                case Y:
                    cur = rects.get(i).y;
                    break;

                case WIDTH:
                    cur = rects.get(i).width;
                    break;

                case HEIGHT:
                    cur = rects.get(i).height;
                    break;

                case AREA:
                    cur = rects.get(i).width * rects.get(i).height;
                    break;
            }
            if (cur < min) {
                min = cur;
                beta_index = i;
            }
        }
        return beta_index;
    }


    public static List<Rect> sortRectsByMinOption(int n, RECT_OPTION option, List<Rect> rects){
        List<Rect> sorted_rects = new ArrayList<>();
        for (int j=0; j < n; j++){
            int beta_index = getMinIndex(rects, option);
            sorted_rects.add(rects.get(beta_index));

            rects.remove(beta_index);
            if (rects.size() == 0) break;
        }
        return sorted_rects;
    }

    public static List<Rect> sortRectsByMaxOption(int n, RECT_OPTION option, List<Rect> rects){
        List<Rect> sorted_rects = new ArrayList<>();
        for (int j=0; j < n; j++){
            int alpha_i = getMaxIndex(rects, option);
            sorted_rects.add(rects.get(alpha_i));

            rects.remove(alpha_i);
            if (rects.size() == 0) break;
        }
        return sorted_rects;
    }



    public static int findLeftMostContourIndex(List<MatOfPoint> contours){
        int index = 0;
        double minX = Integer.MAX_VALUE;
        for (int i=0; i < contours.size(); i++){
            MatOfPoint cnt = contours.get(i);
            double x = boundingRect(cnt).x;
            if (x < minX) {
                minX = x;
                index = i;
            }
        }
        return index;
    }

    /**
     * Sorts n number of contours by x-coordinate in ascending order
     * @param n
     * @param contours
     * @return
     */
    public static List<MatOfPoint> findNLeftMostContours(int n, List<MatOfPoint> contours){
        List<MatOfPoint> widest_contours = new ArrayList<>();
        for (int j=0; j < n; j++){
            int largest_index = findLeftMostContourIndex(contours);
            widest_contours.add(contours.get(largest_index));

            contours.remove(largest_index);
            if (contours.size() == 0) break;
        }

        for (MatOfPoint cnt : contours){
            cnt.release();
        }

        return widest_contours;
    }

    /**
     * gets index of widest contour
     * @param n
     * @param contours
     * @return
     */
    public static int findWidestContourIndex(List<MatOfPoint> contours){
        int index = 0;
        double maxWidth = 0;
        for (int i=0; i < contours.size(); i++){
            MatOfPoint cnt = contours.get(i);
            double width = boundingRect(cnt).width;
            if (width > maxWidth) {
                maxWidth = width;
                index = i;
            }
        }
        return index;
    }

    /**
     * Sorts n number of contours by width in descending order
     * @param n
     * @param contours
     * @return
     */
    public static List<MatOfPoint> findNWidestContours(int n, List<MatOfPoint> contours){
        List<MatOfPoint> widest_contours = new ArrayList<>();
        for (int j=0; j < n; j++){
            int largest_index = findWidestContourIndex(contours);
            widest_contours.add(contours.get(largest_index));

            contours.remove(largest_index);
            if (contours.size() == 0) break;
        }

        for (MatOfPoint cnt : contours){
            cnt.release();
        }

        return widest_contours;
    }

    /**
     * Sorts n number of contours by area in ascending order
     * @param n
     * @param contours
     * @return
     */
    public static int findLargestContourIndex(List<MatOfPoint> contours) {
        int index = 0;
        double maxArea = 0;
        for (int i = 0; i < contours.size(); i++) {
            MatOfPoint cnt = contours.get(i);
            double area = contourArea(cnt);
            if (area > maxArea) {
                maxArea = area;
                index = i;
            }
        }
        return index;
    }

    /**
     * Sorts n number of contours by area in descending order
     * @param n
     * @param contours
     * @return
     */
    public static List<MatOfPoint> findNLargestContours(int n, List<MatOfPoint> contours) {
        List<MatOfPoint> new_contours = new ArrayList<>();

        for (int j = 0; j < n; j++) {
            int largest_index = findLargestContourIndex(contours);
            new_contours.add(contours.get(largest_index));

            contours.remove(largest_index);
            if (contours.size() == 0) break;
        }

        for (MatOfPoint cnt : contours){
            cnt.release();
        }

        return new_contours;
    }
}
```



