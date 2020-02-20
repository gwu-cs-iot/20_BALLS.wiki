### Goal
* To make a smart juggling ball interface with 2 main purposes:
    * Provide a platform to give feedback to a juggler on their technique and where they are lacking.
    * Create lighting patterns on juggling balls based on their flight path to create a unique performance experience 


### General Technical Approach
* The project will have smart juggling balls with LEDs on them that change color based on commands that they are fed from a controller via a radio connection. They may also feature accelerometors to give additional feedback.
* The controller module will gain information about the juggling balls being thrown through the air via a camera feed using blob detection with OpenCV.
* Based on the selected lighting pattern, that information will be used to send commands to the balls to change colors.
#### Predicted technical challenges 
* Latency
* Blob detection being unwieldy with the balls changing color.
* DROPS(Disastrous Reduction of Plummet Speed)


### Demo
**Show demo.py**
