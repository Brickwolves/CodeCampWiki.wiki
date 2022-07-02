# General Setup
There are two important components to controlling your robot: a **Robot Controller (RC)** and a **Driver Station**. The RC is the brain of the robot. Programmers upload code to the RC, and, potentially with an Expansion Hub, plug in the motors and other necessary hardware. Meanwhile, the Driver Station wirelessly connects to the RC and allows users to control the RC with a game controller (such as an xbox controller). There are two methods of achieving this connection. 

## Method 1
We use a Rev Control Hub as the RC, and an android phone as the driver station. The Rev Control Hub is secured onto the robot chassis and hardware (such as motors or an Expansion Hub) is plugged into the Control Hub. The android phone connects to the Rev Control Hub and we plug an Xbox controller into the android phone to control the robot.

**Watch this [video](https://drive.google.com/file/d/1zZS5ZB9N5QBI3igljWWvoF2jiXqou5tk/view?usp=sharing) to get an in-depth explanation from Collin about connecting to a Rev Control Hub.**

![image](https://user-images.githubusercontent.com/56227725/176318584-11c9778f-f608-44a4-b36c-5cd34e7e88da.png)


## Method 2
We use an android phone as the RC (there's some minor setup required to configure an android phone as an RC). It needs to be connected with an Expansion Hub in order to plug in hardware. 

**FIRST details everything in their [control systems manual](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/managing-your-control-system.pdf). See page 5 for using a Rev Control Hub. See page 31 for using an android phone as the RC.**

![image](https://user-images.githubusercontent.com/56227725/176318658-74226440-41ba-4b3b-90d9-fcf03c48c08d.png)




# Connecting Driver Station to the Robot Controller
0. (Make sure the RC is turned on...)
1. Connect to the RC's Wi-Fi
2. Take your Driver Station phone and navigate to the FTC app
3. After a little bit your interface should show it's connected to the RC and you'll be able to see a 'hearbeat' showing the connectivity and then be able to select OpModes (files containing your code) to run.

# Uploading Code
Usually, you can just open up Android Studio to your repository, and connect wirelessly via the ADB Plugin. (A plugin is a mini-application that can be installed onto Android Studio to give you more functionality. You can find more plugins under settings!) However, if this is your first time connecting to a given robot you need to follow one extra step.

0. (Make sure the RC is turned on...)
1. On your computer, open up Android Studio to your FTC repository
2. **If this is your first time connecting to the robot**, connect the RC directly with the computer (via a USB-C cable)
3. Connect your computer's Wi-Fi to the robot's Wi-Fi
4. Open the ADB Plugin panel (there should be a tab labeled **ADB** on the periphery of the screen)
5. Click **Connect** in the ADB Plugin panel
6. Click the green arrow in the top right to upload your code to the robot

If you've uploaded to your robot once, then you may skip step 2. You'll be able to connect to the robot wirelessly from now on.

# Hardware maps
# How to use the driver station and Rev Control Hub (rev control hub tutorial video?)
Familiarity w/ PlugIns
ADB by Yury Polek
Configuring motors
Physical Plugging in of wires
