Adding sensors to your robots allows enhancements in almost all areas. The more a robot has sensors the more it can do autonomously, both in auto and teleOp. In auto this allows for the robot to do different things depending on its surroundings and in TeleOp it means that there is less the drivers have to do manually. One of the most common sensors is a color sensor. A color sensor, as the name would suggest, senses the color of whatever is directly in front of it. 

The sensors we use are [Rev V3 Color Sensors](revrobotics.com/rev-31-1557/). These sensors can sense up to 10mm in front of them and return four values, Red, Green, Blue and Alpha. Each of these values is returned in a number up to 255 as an int. The three color values, Red, Green and Blue, altogether make one color. This graph shows a little bit what this looks like in real life.

![RGB_color_solid_cube](https://user-images.githubusercontent.com/92954010/179401305-5c096d97-7422-4dbf-a540-38326f16484a.png)


So for example, to make a pure color, say red, you want 100% red and 0% the other two. Since 100% of 255 is 255 and 0% is 0, this would look like 255,0,0 because it's always written in RGB order. If you wanted to make a like pink, which is a little blue and a lot red but no green, that could look like 200,0,150. So now that we know how color works we have to figure out how to sense it.

Most of the code for a color sensor comes with the pre written FTC SDK so we don't need to write it ourselves, but to actually access this code you have to put it into your own work.

### Instantiating a Color Sensor
If you go to whatever class you want your color sensor to be in, this could be your drivetrain class if you think the color sensor is part of the drivetrain, your arm class if you have a color sensor on your arm, or in your main robot class if it's its own thing, then you instantiate it the same way you did with almost everything else. At the beginning you write an initial call, with the name of the color sensor class provided, which is `ColorSensor` followed by the name, which can be anything you want, but should make sense, like armColor or floorColor. Make this public so you can access the color sensor from outside the class. This should end up looking something like this `public ColorSensor chassisColor;` Now, in the constructor of the class the sensor is in, write the name of the color sensor, followed by the hardware map call just like for a motor or servo. The only difference is instead of it being DcMotor.class, it will be ColorSensor.class followed by the config name. Finally, it should look like this. `chassisColor = hardwareMap.get(ColorSensor.class, chassisColor);` 

### Using a Color Sensor
Although they have lots of applications, one of the best and simplest ways to use a color sensor is as a boolean in an `if` or `while` statement. Because they return an integer, we have to make this boolean ourself. Try making something that drives your robot forwards until it sees red. All you should need for this is the logic you've already learned plus the call for a color sensor, which is just `colorSensor.red` or whatever color you want.
