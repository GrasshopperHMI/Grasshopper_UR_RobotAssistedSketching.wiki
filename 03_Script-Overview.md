
# **Robotic Sketching with Grasshopper**

This repository contains Grasshopper definitions designed for robotic sketching tasks, focusing on generating and optimising patterns for robotic arms.

## **Overview**
The repository includes three main Grasshopper definitions, each exploring different computational strategies for robotic sketching:

1. **Image Sampler for Circle Grid Patterns**  
   Generates a grid pattern of circles based on an image. The radius of each circle is determined by the brightness of the corresponding section of the image. The grid's resolution and spacing between points can be adjusted, allowing for varying levels of detail and pattern density.
You can refer to the sample images and YouTube videos provided for examples of how to swap the image in the definition.

2. **Vector Tracing with Rooster Plugin**  
   Converts raster images into vector illustrations using the *Rooster* plugin. The robotic arm traces the vector paths by moving through target planes created along the paths. The resolution of the sketch can be adjusted by varying the number of target points along the paths.
_Step-by-step instructions for setting up the workflow are outlined within the Grasshopper definition_

3. **Optimised Pathfinding with Salesman Problem**  
   Utilises the Travelling Salesman Problem algorithm to sort vector paths, optimising the robot's route. This reduces production time by minimising unnecessary movements and improving task efficiency.

## **Computational Logic**
The general computational logic for robotic sketching involves the following steps:
1. The robotic arm moves to the starting point of a curve.
2. It sketches along the curve using the defined target points.
3. Once the final target point on the curve is reached, the robotic arm exits the curve.
4. This process is repeated for each subsequent curve until the final curve is completed.
5. After completing all curves, the robotic arm returns to its home position.

## **Key Features**
- Grasshopper definitions for image-based sketching tasks.
- Adjustable resolution and grid spacing for detailed artistic control.
- Integration with robotic arms, focusing on path optimisation and task efficiency.