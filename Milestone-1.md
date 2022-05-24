
<h1>Milestone 1: Obstacle avoidance</h1>
<h2>Description:</h2>
<p>In the modern automotive industry, the cars have many different features. The obstacle avoidance feature is one of the features that can be used to prevent crashes and make the driving experience safer. In this project the car is able to detect the obstacles around it using sensors and position itself accordingly. We used this function in manual control and cruise control to make sure user will not crash on the obstacles. In cruise control, car will automatically stop and go back when it detects an obstacle within the range of 3 meters.</p>
<h2>Functional Requirement</h2>
<ol>
<li>The sensors must be able to detect obstacles close to it( less than 3m range) </li>
<li>The system can overwrite manual control and stop if it would crash into obstacles </li>
<li>The system can notify the user about obstacles that are currently close to the car (less than 1m range). </li>
</ol>
<h2>Non-functional Requirement</h2>
<ol>
<li>The car must be able to detect the obstacles surrounding it in less than 1 second.</li>
</ol>
<h2>User Stories</h2>
<ol>
<li>As a user, I want my car to detect the objects around me and stops in a certain range so that the crashes are prevented.</li>
<li>As a user, I want obstacle avoidance function to work within a good range so that car does not stop when there is no danger of having a crash</li>
</ol>
<h2>Scenario</h2>
<p>The driver drives his car manually. However, the driver does not see another car that the car is going to the same direction of. The obstacle avoidance feature detects the other car and automatically stops the car, potentially preventing a crash.  </p>
