# State Machines and Enums
### States
Almost every subsystem you will see on an FTC robot will be controlled by a controller and have multiple positions it can be in. This can be an arm that goes up, in the middle or down, a shooter that is on or off, or a turret that can be facing in any of five or more directions. To control these you could either have a button that makes it go to each position, or you could have one or two buttons control the whole thing. You can think of it like a list of positions. For this example let's use an arm that can either be up, in the middle or down. You could have one button and cycle through the list, if it's in down and you hit the button then it goes to middle, if it's in the middle it goes up, if it's up it starts back around at down, alternatively you could have two buttons and go in either direction to speed things up. This is better if you've got a long list and you don't want to cycle all the way around. 
### Enums
Before we do any of this you have to find a way to make these different positions. Intuitively, this can be done with a variable, however to make it easier to understand what you're doing you can use a new type of variable, called an Enum. An enum is a type of variable where instead of having a value that is a number or character you have something that can be a list of characters, like a word. This differs from strings because you can make a set list of words that it can be instead of just being able to assign any sort of mix of letters. The benefit of enums as opposed to integers or doubles is that it makes it easier to know what it means, so if I say that `if(armPos == 1){}` and `if(armPos == 2) {}` it's harder to remember which goes to which, with an enum you could write something like `if(armPos == position.UP){}` then I know for sure that it's supposed to go up. The downside of enums however is that they're  more complicated to instantiate than other things. 
#### Instantiating Enums
To instantiate an enum start out by writing private or public depending on where you want just like any other variable, followed by the variable type, enum, and the name which we'll call armPos. Now instead of writing an equal sign and saying what you want it to be you have to write a brace, inside this brace you want to write all the states it can be, which are normally capitalized, separated by commas. You should have something that looks like this.

```
public enum ArmPos {

     TOP, MIDDLE, BOTTOM

}
```

So we just created a type of variable, we didn't actually create a new variable, to create a new variable you do the same thing you would to create any other variable, just with your newly made enum instead of double or int, and instead of just saying equals 1 you have to say equals, then the name of the enum, period, one of the enum's states, this should look like `ArmPos currentArmPos = ArmPos.TOP;`

#### Switch Statements
Now that we have an Enum we need to make it do something. To make the system we talked about earlier with the switches on the list we have to make something called a switch statement, fortunately, Java makes this really easy. What we want our state machine to do, is when a button is pressed, depending on what value our enum is at, change to a different enum state. To start simple, the first thing was that we needed to do something when a button is pressed, so let's start with an if statement for the button. Lets make it on tap so that this doesn't just keep happening a million times if you accidentally hold the button for too long. Inside this if statement lets get started on the switch statement. In a nutshell what a switch statement does, is depending on the state variable you input it runs a certain section of code. This is done in a line that looks like this `switch (currentArmPos){}` The reason the variable is currentArmPos is that that is our enum, and that will allow us to switch what code happens depending on the enum. So now in the braces write the first case, this just looks like `case UP:` or whatever your enum state is. In the line beneath this write what code you want to happen when this case is implemented, which will happen when the button is pressed and if the enum is in that state. Say the state is up and you want to have it cycle to down when the button is pressed and it's in up, then what your code should look like is:

```
switch (currentArmPos){

    case UP:
         currentArmPos = ArmPos.DOWN;
         break;

}
```

Add a break statement after each case so it knows the case is over.
Now you can write the same thing for each case, when you're done it should look like this, only with your own enum names and preferences.

```

switch (currentArmPos){

    case UP:
         currentArmPos = ArmPos.DOWN;
         break;

    case MIDDLE:
         currentArmPos = ArmPos.UP;
         break;

    case DOWN:
         currentArmPos = ArmPos.MIDDLE;
         break;


}
```

### Making it do something

So now we have this great switch statement that does absolutely nothing when you actually run it. If we want to make it do something it's actually very simple, all you need to do is in each of these cases, put whatever code you want to run when it changes, say you want the servo to move to that position when it's clicked just put the method for moving that servo into there. That should look like this:

```

switch (currentArmPos){

    case UP:
         currentArmPos = ArmPos.DOWN;
         robot.arm.down()
         break;

    case MIDDLE:
         currentArmPos = ArmPos.UP;
         robot.arm.up()
         break;

    case DOWN:
         currentArmPos = ArmPos.MIDDLE;
         robot.arm.middle()
         break;


}
```

