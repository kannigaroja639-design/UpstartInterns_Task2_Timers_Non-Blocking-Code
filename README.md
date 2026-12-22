UpStartInterns – Task 02: Timers and Non-Blocking Code

1. Project Overview

- This project demonstrates non-blocking programming using the Arduino "millis()" function.
- The main objective is to control two LEDs independently at different time intervals without using the "delay()" function.
- In this project, two LEDs connected to an Arduino Uno blink at different rates using independent timers.

2. Objectives

- Understand the concept of non-blocking code.
- Implement timing using the "millis()" function.
- Avoid using the "delay()" function.
- Control two LEDs independently.
- Execute multiple tasks at different time intervals.
- Improve program responsiveness.

3. Components Required

- Arduino Uno
- 1 Red LED
- 1 Green LED
- 2 × 220Ω resistors
- Jumper wires
- Wokwi Online Simulator

4. Circuit Connections

Component| Arduino Pin
Red LED positive| D8 through 220Ω resistor
Red LED negative| GND
Green LED positive| D9 through 220Ω resistor
Green LED negative| GND

A separate 220Ω resistor is connected to each LED to limit current.

5. Working Principle

- The Arduino "millis()" function returns the number of milliseconds elapsed since the program started.
- Instead of using "delay()", the program continuously checks whether the required time interval has passed.

Two independent timers are implemented:
- Red LED (D8) toggles every 1000 milliseconds.
- Green LED (D9) toggles every 300 milliseconds.

Whenever the specified interval is reached, the corresponding LED changes its state from HIGH to LOW or LOW to HIGH.

Both LEDs operate independently without blocking the main loop.

6. Source Code

The Arduino program is available in:

"src/Task02_Timers_NonBlocking.ino"

The program uses:

- "millis()" for measuring elapsed time.
- "previous1" and "previous2" to store previous timer values.
- "interval1" and "interval2" to set different timing intervals.
- "digitalWrite()" to control LED states.
- "digitalRead()" is not required because LED states are maintained using Boolean variables.

No "delay()" function is used in the program.

7. Expected Output

LED| Arduino Pin| Toggle Interval
Red LED| D8| 1000 ms
Green LED| D9| 300 ms

Expected observations:

1. The red LED blinks slowly.
2. The green LED blinks faster.
3. Both LEDs operate simultaneously.
4. Each LED follows its own timing interval.
5. The main loop continues executing without waiting.

8. Testing and Validation

Test Case| Expected Result
Red LED timing| Toggles every 1000 ms
Green LED timing| Toggles every 300 ms
Independent operation| Both LEDs operate simultaneously
Blocking check| No "delay()" function used
Timer check| "millis()" used correctly
Pin configuration| LEDs connected to D8 and D9

9. Advantages of Non-Blocking Code

- Multiple activities can run independently.
- The program does not pause while waiting for a timer.
- The Arduino can respond to other inputs during timing operations.
- Multiple timing operations can be managed easily.
- Improves the responsiveness of embedded systems.
- Makes programs easier to expand.

10. Why millis() Instead of delay()?

- The "delay()" function pauses the execution of the program for a specified amount of time.
- During this period, the main loop cannot continue performing other tasks.
- The "millis()" function allows the Arduino to measure elapsed time while continuing to execute other instructions.
- Therefore, "millis()" is more suitable for applications that require multiple independent operations.

11. How to Run the Project

Using Wokwi Simulator

1. Open https://wokwi.com/
2. Create a new Arduino Uno project.
3. Add two LEDs and two 220Ω resistors.
4. Connect the red LED to digital pin D8.
5. Connect the green LED to digital pin D9.
6. Connect both LED negative terminals to GND.
7. Copy the Arduino source code into the "sketch.ino" editor.
8. Click the Start Simulation button.
9. Observe both LEDs blinking independently at different rates.

12. Conclusion

- This project successfully demonstrates non-blocking programming using the Arduino "millis()" function.
- By implementing two independent timers, the red and green LEDs blink at different time intervals without using the "delay()" function.
- This project helped develop an understanding of timer-based programming, independent task execution, and responsive embedded systems.
Topic: Timers and Non-Blocking Code
Platform: Arduino Uno and Wokwi Simulator
Status: Completed
