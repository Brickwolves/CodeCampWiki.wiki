# Why We Need Driver Oriented Control

In a basic steering system, drivers maneuver their robot relative to where the robot is facing. 

![image](https://user-images.githubusercontent.com/56227725/176305360-e2684e4f-0cb3-42a7-bb65-fe00c9b922a4.png)

This works great for drivers, except when you add in all of the other game factors. FTC games are fast-paced and driver's must focus on a lot more than just driving such as shooting rings (Ultimate Goal) or transporting ducks (Freight Frenzy). Steering needs to be intuitive for the users so that no matter what direction the robot is facing, movement on the joystick parallels the robot's movement on the field... enter **Driver Oriented Control**.

In essence, Driver Oriented Control separates _rotation_ from _translation_. In other words, strafing is NOT impacted by turning or the robot's current heading. This allows the driver's a lot more freedom and the ability to do things like this:

![image](https://user-images.githubusercontent.com/56227725/176305864-6f60cf86-6287-4668-a8de-7e08ec861670.png)

Pretty cool right? This leveled up Lupine's and Wolfpack Machina's level of play throughout their first season, and we'll show you guys how to code it up for
your own robots! Let's get started

# How to Code Driver-Oriented Control
We need to implement the `shift` method in MathUtils. It will return a `Point`, and take a `Point` and a `double shiftAngle` as parameters:
```Java
    public static Point shift(Point p, double shiftAngle){

    }
```
Next, we'll get the X and Y of the input `Point p` into a `rawX` and `rawY` variables:
```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
    }
```
Then, we'll implement the math equations we have. To do this, we'll need to use the method `Math.cos` and `Math.sin` to get cosine and sine, and we'll need to use `Math.toRadians` to convert our measurements, in degrees, to radians, which is what `Math.cos` and `Math.sin` are programmed to use. Here's the two equations we'll be implementing (you can view them better [here](https://www.desmos.com/calculator/ras3roch2y)):
* To shift X, with X as the unshifted X and Y as the unshifted Y, and A as the angle to shift: `x * cos(a) - y * sin(a)`
* To shift Y, with X as the unshifted X and Y as the unshifted Y, and A as the angle to shift: `x * sin(a) + y * cos(a)`
Let's take a look at what those equations will look like in out method, setting `x` to be the shifted `rawX` and `y` to be shifted `rawY`:
```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
        double x = (rawX * Math.cos(Math.toRadians(shiftAngle))) - (rawY * Math.sin(Math.toRadians(shiftAngle)));
        double y = (rawX * Math.sin(Math.toRadians(shiftAngle))) + (rawY * Math.cos(Math.toRadians(shiftAngle)));
    }
```
Finally, let's return those as a point:
```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
        double x = (rawX * Math.cos(Math.toRadians(shiftAngle))) - (rawY * Math.sin(Math.toRadians(shiftAngle)));
        double y = (rawX * Math.sin(Math.toRadians(shiftAngle))) + (rawY * Math.cos(Math.toRadians(shiftAngle)));
        return new Point(x, y);
    }
```
Congrats, you have a program that shifts things around the origin!
# Implementing Driver-Oriented Control
Now let's actually use this shift in our Tele-Op. Where our Tele-Op says:
```Java
        double drive = controller.rightStick().y;
        double strafe = controller.rightStick().x;
        double turn = controller.leftStick().x;
```
We're going to instead shift the `rightStick` points by the current angle, which we can find using `robot.imu.getAngle()`. This gives us a point back, so we can keep the same `.x` or `.y` syntax at the end.
```Java
        double drive = MathUtils.shift(controller.rightStick(), robot.imu.getAngle()).y;
        double strafe = MathUtils.shift(controller.rightStick(), robot.imu.getAngle()).x;
        double turn = controller.leftStick().x;
```
Now, each of our points will be shifted before being an input into `drive` and `strafe`! We've successfully coded Driver Oriented Control.