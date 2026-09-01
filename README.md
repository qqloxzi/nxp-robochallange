# nxp-robochallange
NXP Cup Autonomous Robot - Vision Software
This script provides the core image processing and control logic for an autonomous vehicle participating in the NXP Cup.

Key Features:

Line Tracking: Uses Grayscale, Gaussian Blur, and Binary Thresholding to isolate the track line. Calculates the center point (centroid) using image moments.

PD Steering Control: Implements a Proportional-Derivative (Kp=0.5, Kd=0.2) controller to calculate smooth steering angles and prevent oscillation.

Dynamic Speed Adjustment: Automatically reduces motor speed during sharp turns and accelerates on straight sections.

Obstacle / Finish Line Detection: Halts the vehicle if a massive white object covers more than 40% of the camera's Region of Interest (ROI).

Intersection Logic: Ignores wide, thin horizontal lines (width > 80%, height < 50px) to prevent the car from turning off the main track at crossroads.