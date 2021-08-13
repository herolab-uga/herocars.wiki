## About
An interface is within the Unity application that will allow you to connect to the RC car and interact with the car. 
## Download
To use this interface, download the zip [here](https://drive.google.com/file/d/1c5N66ifdT2gVT21RuaAA4seZ8EJyo2wX/view?usp=sharing).

Unzip it and run LTG_PROJECT_3D_SIMULATION.exe

Finally Click RC Car Interface!
## Instructions
Below is what you will see when you open up RC car interface.

<ol>
<li>PID Constant Values - Each of these values will change the constant within the PID controller running on the car.</li>
<li>Speed - Changes the minimum and maximum speed the car will travel.</li>
<li>Results
<ol>
<li>Avg Error- The average of errors the car reported during a race.</li>
<li>Last Lap - Time of last lap driven</li>
<li>Score - Calculated based on time, distance, and speed. Rewards for higher average speed, shorter time, and error closeness to 0</li>
</ol>
</li>
<li>IR Tracker Indicators
<ol>
<li>Yellow - Car is either disconnected or not currently on the track.</li>
<li>Red - IR sensor reported line not under it.</li>
<li>Green - IR sensor reported line is currently under it.</li>
</ol>
</li>
<li>Current Lap Time - Current time spent on one race designated by user.</li>
<li>Menu - Takes you back to main menu.</li>
<li>Start Race - Clicking this will start the timer and will start the collection of average, error, time and speed.</li>
<li>Reset Interface - Reloads application incase of error or connection issue.</li>
<li>Black Line - If it says black line, the car is currently looking for a black line to follow, if it says white line, the car currently is looking for a white line to follow.</li>
<li>Controller Dropdown
<ol>
<li>PID Controller - If selected, car automatically looks for line and will start following automatically.</li>
<li>Manual Controller - Allows user to control car manually using arrow keys on keyboard.</li>
</ol>
</li>
<li>Network Options
<ol>
<li>Hostname - Enter IP address of the car you would like to connect to.</li>
<li>Is Connected - Will be red if no car is connected, and turns green if one is connected.</li>
<li>Connect Button - Sends a request to the car to connect to it. May have to click twice to connect.</li>
</ol>
</ol>
