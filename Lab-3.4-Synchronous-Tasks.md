## Welcome to Synchronous Tasks!
You can strafe, you can turn, you can move a servo! But you can't do them at the same time... Autonomous periods are only 30 seconds. Certainly not enough time to be strafing, turning, and then stopping just to raise the bulldozer. When we do autos, we want to be able to lift our bulldozer, WHILE moving at the same time! 
<br></br>
<br></br>
### Well, we have one solution here: 
We can create two different strafe methods. One that strafes while setting the bulldozer to UP, and another that strafes while setting the bulldozer to DOWN. We can call them `strafeBullDozerUp()` and `strafeBullDozerDown()`. But say you have multiple pieces of hardware that you want to control while strafing. For example, let's say we have an arm and a claw. Okay, well we can create new strafe methods for setting the claw and arm to their respective positions. We'll call them `strafeArmUpClawOpen()`, `strafeArmUpClawClose()`, `strafeArmDownClawOpen()`... oh wait a sec. We now have 6 different methods... Making new methods is not feasible whatsoever. We want to have a single strafe method, that executes a customizable task when it runs. Well, meet Java Interfaces. (Don't worry, this detour will be totally worth it)

## Interfaces
**A Java interface is a special type of class, that acts as basically an outline for another class.** For example, if a car company is designing their cars, they know automatically every car needs to drive. They can create an interface, that outlines what methods every `Vehicle` needs to be able to do. They have a blueprint for their blueprints basically. So let's go to IntelliJ and make our new project called CarDealership. In the src folder, we can add a new file called an "Interface" and we'll name it `Vehicle`. Since we know every Vehicle needs to drive, let's create our outline.

```Java
// An Interface is an outline for a class
public interface Vehicle {

    // Methods are not fully written because they will be implemented by another class

    /**
     * @param miles
     * @param mpg
     */
    void drive(double miles, double mpg);
}
```
You'll notice we use the keyword `interface` instead of `class`, and that we didn't include a body with our `drive` method. Access modifiers are also a little bit different with interfaces, so let's ignore them for now.
<br></br>

### Using the Interface
Now let's make a new car that follows this outline.
* Create a new java file called Truck
* Use the `implements` keyword to designate that our car follows the `Vehicle` outline

```Java
// The Truck class 'implements' the unwritten methods of the Vehicle interface
public class Truck implements Vehicle {

    /**
     * @param miles
     * @param mpg
     */
    @Override
    public void drive(double miles, double mpg) {
        System.out.println("My truck drove " + miles + " miles!");
    }

    public void loadTrukBed(int num_items){
        // do stuff
    }
}
```

Let's make a second car that follows this outline.
* Create a new java file called Buggie
* Use the `implements` keyword to designate that our car follows the `Vehicle` outline

```Java
// The Buggie class 'implements' the unwritten methods of the Vehicle interface
public class Buggie implements Vehicle {

    /**
     * @param miles
     * @param mpg
     */
    @Override
    public void drive(double miles, double mpg) {
        System.out.println("My buggie drove " + miles + " miles!");
    }

    public void loadTrunk(int num_items){
        // do stuff
    }
}
```

Go to your Main.java file now and let's create some new cars! As usual, we can call our methods as well:
```Java
Truck myTruck = new Truck();
Buggie myBuggie = new Buggie();

myTruck.loadTruckBed(5);
myTruck.drive(10, 10);

myBuggie.loadTrunk(2);
myBuggie.drive(30, 30);
```
What's important to note is that the `myBuggie` variable is both a `Buggie` AND a `Vehicle`. The same goes for the `myTruck` variable. It is both of type `Truck` and it is of type `Vehicle`. However, you'll see when you run your code that the `myBuggie.drive()` method prints something different than the `myTruck.drive()` method. They both follow the outline that the `Vehicle` interface gives by **implementing** the `drive()` method. It's just that they implement them differently.
<br></br>
<br></br>
Why don't we make a list of all the vehicles we have in store. Since `myBuggie`, and `myTruck` are both of type `Vehicle`, we can make a new ArrayList that contain elements of type `Vehicle`. Then let's add `myBuggie` and `myTruck` to the list.
<br></br>
_Note: You can import the ArrayList using [Option + Enter (for mac)] or [Alt + Enter (for Windows)]_
```Java
ArrayList<Vehicle> vehicles = new ArrayList<>();
vehicles.add(myBuggie);
vehicles.add(myTruck);
```
Why don't show off what our cars can do by making each one drive. Let's use an enhanced for-loop to do so. Can you predict what will happen when we call the `drive()` method for each vehicle?
```Java
ArrayList<Vehicle> vehicles = new ArrayList<>();
vehicles.add(myBuggie);
vehicles.add(myTruck);

// Doesn't matter if it's a Truck or Buggie, we can call the drive method anyway
// because the Vehicle outline tells us EVERY vehicle has a drive method
for (Vehicle vehicle : vehicles){
    vehicle.drive(10, 20);
}
```
The above prints out:
<br></br>
`"My buggie drove 10 miles!"`
<br></br>
`"My truck drove 10 miles!"`

WOW. Okay we had two vehicles, one was a buggie, and one was a truck, but we generalized them to vehicles. Despite their being vehicles, their `drive()` methods had DIFFERENT BEHAVIORS!!
Why don't we get some more practice with this. Let's create a static method above our `main()` method called `moveCar()`. It takes in a parameter of type `Vehicle` and calls the vehicle's `drive()` method. (We know this works because the `Vehicle` outlines that EVERY implementation has a `drive()` method.
```Java

public static void moveCar(Vehicle vehicle){
    vehicle.drive(10, 10);
}

public static void main(String args[]){
   ...
```

We can call our `moveCar()` method now on the `myBuggie` and the `myTruck` variables because **they both are implementations of the `Vehicle` interface**
Let's do that after our enhanced for-loop.
```Java
moveCar(myBuggie);
moveCar(myTruck);
```
What does these method calls do?
They print out:
<br></br>
`"My buggie drove 10 miles!"`
<br></br>
`"My truck drove 10 miles!"`

Great! We're abstracting away from the Car Dealership now, but this is a very important part. We don't have to use a file to create a new **implementation** of the `Vehicle` interfaces; rather, we can make a new implementation right in the `main()` method like this:
```Java
Vehicle mySportsCar = new Vehicle() {
    @Override
    public void drive(double miles, double mpg) {
          System.out.println("My sports car drove " + miles + " miles!");    
    }
};
```
OK, what's going on here? We declared a variable named `mySportsCar` of type `Vehicle`. Then we instantiated it with a new vehicle. BUT, because `Vehicle` is just an outline for a class, we have to implement it during instantiation. What do you think will happen if we call `moveCar()` on `mySportsCar`? (Remember, the `moveCar` method calls the vehicle's `drive()` method.) Let's try it:
```Java
moveCar(mySportsCar);
```
This prints out:
`"My sports car drove 10 miles!"`

You're probably wondering, why are we learning this? So here comes the cool part.

## Updating the Strafe Method
We want each strafe to execute a custom task. What if we were to create an interface called Task that has a single method, `execute()`. Lucky you I already included this in your Utilities folder on Android Studio. Please check out your Task.java file.
