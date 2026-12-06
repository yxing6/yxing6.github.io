+++
date = '2026-09-13'
draft = false
title = 'Autonomous Driving Robot'
weight = 3
+++

## Autonomous Driving Robot

**UBC ENPH 353**

- Soldered H-Bridges for motor control and used an STM32 microcontroller and Pulse Width Modulation output to implement differential rear wheel drive.
- Designed and soldered a reflective optical analog sensor circuit, applying PID control for error correction on front wheel steering.
- Fabricated robot components using waterjet cutting, laser cutting, lathe, and milling tools.
- Extended autonomous functionality in Robot Operating System with Gazebo simulation in Python.
- Trained a classification neural network to recognize license plate characters from image sensor feed. Taught the robot line-following using reinforcement learning.

## The Robot

<div class="fig-row">
  <figure class="fig">
    <img src="/images/projects/robot.jpg" alt="Robot at the start gate of the Engineering Physics competition track">
    <figcaption>Competition day, ready at the start gate</figcaption>
  </figure>
  <figure class="fig">
    <img src="/images/projects/robot-1.jpg" alt="Robot on the rocky section of the course in the lab">
    <figcaption>Testing on the course in the project lab</figcaption>
  </figure>
</div>

## Simulation in ROS and Gazebo

<figure class="fig">
  <img src="/images/projects/robot-line-following.jpg" alt="Gazebo line-following simulation with Python code and a binary threshold view">
  <figcaption>Line following in Gazebo: the camera frame is thresholded to a binary image to find the track and steer back to its centre</figcaption>
</figure>

<figure class="fig">
  <img src="/images/projects/robot-image-tracking.jpg" alt="Gazebo world with a detected clue board and its perspective-corrected view">
  <figcaption>Spotting a clue board in the Gazebo competition world and warping it to a front-on view with a perspective transform</figcaption>
</figure>
