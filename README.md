# FRC Java Programming — Skills Check

Name: Logan Westerlund  Date: 12/10/2026   Score: ______ / 100

Time: 60 minutes. Closed book, no IDE, no computer, no Google. Write your thinking when you are not sure — a good reason behind a wrong answer still earns points. You are writing by hand, so small typos will not lose you points.

This is not a test of WPILib class names. It tests whether you understand how Java behaves: values, objects, loops, method design and debugging.

## Part A — Predict the output (18 points)

**A1 (6 points).** What does this print? Give both lines, then explain in one sentence why the two answers differ, or do not differ.

```java
int a = 5;
int b = a;
b = 9;
System.out.println(a);

int[] x = {5};
int[] y = x;
y[0] = 9;
System.out.println(x[0]);
```

Line 1: Line one shows int a and b which a = 5 and b = a but b is also 9 and when the system prints out the code it will show up as *a* which is 5 Line 2: Line two is kinda the same as Line 1 but adding brackets you still have to same numbers but now theres a [0] in the system print out and x which equals to {5} is outside of the bracket in the System when you multiply those two you get 0 so it will print out 0 or [0]

Why: I think they differ because the codes are very different from eachother as we can see the first line is printing out a which equals to 5 so it will print out the number 5 as for second line it will print out 0 or [0] because your multiplying 5 by 0 which will just get you 0 again.

&nbsp;

&nbsp;

&nbsp;

**A2 (6 points).** A robot loop runs once every 20 ms, so 50 loops is one second. What does this print?

```java
int loops = 75;
double secondsA = loops / 50;
double secondsB = loops / 50.0;
System.out.println(secondsA); first line
System.out.println(secondsB); second line
```

First line: The first one will print out 50 loops every 20 ms and 20 ms in seconds is 0.02 seconds which is still 20 ms so if it ran 50 spins every 20 ms it print out 100 spins every second Second line: The second line is just the same thing as the first but you add .0 so it still be the same as line one
**A3 (6 points).** What does this print?

```java
public class Counter {
    private static int made = 0;
    private int value = 0;

    Counter() {
        made = made + 1;
        value = value + 1;
    }

    public static void main(String[] args) {
        new Counter();
        new Counter();
        Counter c = new Counter();
        System.out.println(c.value + " " + made);
    }
}
```

Output: 

## Part B — Find the bug (24 points)

For each snippet: say what is wrong, say what it will actually do when the robot runs, and write the fix. There may be more than one bug.

**B1 (8 points).** The intent: drive the robot only when the stick is pushed clearly past 0.1 in either direction.

```java
double stick = m_controller.getLeftY();

// deadband
if (stick > 0.1 || stick > -0.1) {
    m_drivetrain.drive(stick);
}
```

What is wrong, and what will the robot do: theres nothing in the parentheses so the robot will go nowhere and won't move at all.

&nbsp;

&nbsp;

Fix: add a button in the parentheses (ex: double stick = m_controller.getLeftY(Y)

&nbsp;

&nbsp;

**B2 (8 points).** The intent: add up every speed in the array.

```java
double[] speeds = {1.0, 2.0, 3.0};
double total = 0;
for (int i = 1; i <= speeds.length; i++) {
    total = total + speeds[i];
}
```

What is wrong, and what will happen: The total is equaled to the total which is addistion to speed which is i and i = 1 and 1+0=1 so the robot will move at the speed of 1

&nbsp;

&nbsp;

Fix: Make the double total speed into a different number but 0

&nbsp;

&nbsp;

**B3 (8 points).** The intent: only do the Automatic action when the string says "AUTO", and only when the setting is on.

```java
String mode = SmartDashboard.getString("Mode", "TELEOP");
boolean enabled = true;

if (mode == "AUTO" && enabled = true) {
    runAuto();
}
```

What is wrong, and what will happen: there is not string attached to runAuto and it won't do an Automatic action when there is no string attach to the runAuto code

&nbsp;

&nbsp;

Fix: add String mode to the Auto so it can run (String mode = runAuto();

&nbsp;

&nbsp;

## Part C — Write code (38 points)

**C1 (10 points).** Write a method that returns the average of a `double[]`. It must return 0 if the array is empty or null. Do not change the array.

```java
` public static double average(double[] values) {
    if (values == null || values.length == 0) {
        return 0;
    }

    double sum = 0;

    for (int i = 0; i < values.length; i++) {
        sum += values[i];
    }

    return sum / values.length;
}

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

**C2 (12 points).** Robots cannot change speed instantly. Write a method that limits how much the speed can change in one loop.

```java
/**
 * Moves current closer to target, but by no more than maxStep.
 *   current 0.0, target 1.0, maxStep 0.1  ->  0.1
 *   current 0.0, target 1.0, maxStep 0.5  ->  0.5
 *   current 0.5, target 0.0, maxStep 0.1  ->  0.4
 *   current 0.05, target 0.0, maxStep 0.1 ->  0.0   (do not overshoot)
 */
public static double slewLimit(double current, double target, double maxStep) {
```

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

**C3 (16 points).** This interface already exists elsewhere in the code:

```java
public interface Sensor {
    double read();   // returns the current distance in meters
}
```

Write a class called `AveragingSensor` that implements `Sensor`. It wraps another `Sensor` and returns the average of the last 5 readings. Until it has 5 readings, it returns the average of the readings it has. It must work with any `Sensor`, not just one type.

```java
public class AveragingSensor implements Sensor {
```

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## Part D — Explain and reason (20 points)

**D1 (6 points).** A student writes `Thread.sleep(1000)` inside the robot's `periodic()` method to wait for a motor to reach its position. Explain why this is a bad idea in a robot loop, and say what they should do instead.
I think it be a bad idea because the robot would loop 1000 time and it be to much for the robot to handle of a periodic time so instead the student should lower the Thread.sleep to a lower number and not put it in the 'periodic()'

&nbsp;

&nbsp;

&nbsp;

&nbsp;

**D2 (6 points).** Explain the difference between `==` and `.equals()` in Java, and say which one is correct for comparing two `String` values. Give one sentence on why the wrong one sometimes still works. The difference between '==' and '.equals()' is == is something that the code will run in like for example: double secondsA = loop means that whenever a code say System.out.println() if you put double secondsA in the brackets in System.out.println() it will listen to what is = to that code (System.out.println(double secondsA)) .equal() you can connect it to something like String (ex: String.equal()) and you can 

&nbsp;

&nbsp;

&nbsp;

&nbsp;

**D3 (8 points).** A robot drives correctly in teleop, but the autonomous path turns the wrong way, and the same thing happens on two different robots. Describe how you would find the cause. Name at least three specific things you would check, in the order you would check them, and say what result would prove each one.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

**Bonus (+5 points, optional).** Write a method that takes a `String` and returns the character that appears most often, ignoring spaces. If two characters tie, return the one that appears first. Say what happens with an empty string.

```java
public static char mostCommon(String text) {
```

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

---

End of quiz.
