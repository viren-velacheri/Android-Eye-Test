# Eye Test App

An Android app that estimates a person's eyeglass prescription without a ruler. An ultrasonic sensor mounted on the back of the phone measures the distance between the user's face and the screen as they view 20 images and letter patterns.

Built in summer 2016 through UT Austin's Research Methods Program under Dr. Ruth Shear.

**[Watch the demo](https://www.youtube.com/watch?v=2kge7nYqPdE)**

<img src="./images/eyetest6.png" alt="The app running on a phone with the ultrasonic sensor mounted behind it" width="600">

## How it works

1. The app shows a series of 20 images, patterns and letters.
2. For each one, the user moves the phone to the closest and farthest distances at which the image stays sharp, then taps to record.
3. An ultrasonic sensor, connected to the phone through an IOIO board, measures each distance automatically.
4. After the last image, the app shows average distances for the patterns and letters, plus a projected prescription based on the refractive error formula (1 / distance, in diopters).

Existing eye test apps asked users to measure distance by hand with a ruler. The sensor makes the measurement automatic and more consistent.

## Tools

Java, Android SDK, IOIO board, ultrasonic distance sensor

## Presentation slides

<details>
<summary>Show slides</summary>

![Slide 1](./images/eyetest0.png)
![Slide 2](./images/eyetest1.png)
![Slide 3](./images/eyetest2.png)
![Slide 4](./images/eyetest3.png)
![Slide 5](./images/eyetest4.png)
![Slide 6](./images/eyetest5.png)
![Slide 7](./images/eyetest6.png)
![Slide 8](./images/eyetest7.png)
![Slide 9](./images/eyetest8.png)
![Slide 10](./images/eyetest9.png)
![Slide 11](./images/eyetest10.png)
![Slide 12](./images/eyetest11.png)
![Slide 13](./images/eyetest12.png)
![Slide 14](./images/eyetest13.png)
![Slide 15](./images/eyestest14.png)
![Slide 16](./images/eyetest15.png)
![Slide 17](./images/eyetest16.png)
![Slide 18](./images/eyetest17.png)
![Slide 19](./images/eyetest18.png)
![Slide 20](./images/eyetest19.png)
![Slide 21](./images/eyetest20.png)

</details>
