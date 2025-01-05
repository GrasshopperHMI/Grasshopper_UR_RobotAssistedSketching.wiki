# Usage Instructions

This section provides detailed steps for using the Grasshopper definitions effectively.

## 1. Using Grasshopper Definitions with Rhino Geometry
Many components in the Grasshopper definitions reference Rhino geometry. It is strongly recommended to use both assets in tandem to ensure proper functionality.

## 2. Structure of Grasshopper Definitions
The Grasshopper definitions are divided into five main sections:

### Section 1: Design Parameters
This section sets up design parameters related to the robotic system, specifically for the Universal Robot. It includes configuration of the **end-effector**, which is the tool or device attached to the robot's arm used for performing tasks (e.g., a pen or sharpie for sketching).

### Section 2: Task Planning
Here, you define the tasks you want the robot to perform. This involves converting task sequences into a series of target planes.

### Section 3: Target Compilation with Home Position
This section compiles the target planes and sets up the robot's home position. The home position is typically a safe configuration where the robot can easily change its end-effector or retrieve the built artifact safely.

### Section 4: Communication with the Physical Robot
This section deals with methods for sending commands to the robot. Options include transmitting commands via internet protocol (IP) or exporting robot-specific code (e.g., manufacturer-specific file formats) that can be uploaded to the robot later.

### Section 5: Visualization
The final section provides real-time feedback to users, indicating potential issues like operational range violations or limitations in file size for Universal Robots. It also offers tools to simulate robot movements before executing commands on the physical robot.

## 3. Guidance for Advanced Sections
As a rule of thumb, leave Sections 3 and 5 unchanged unless you have domain expertise.

---

# Interacting with Design Parameters

Several design parameters have been set up to allow user interaction:

## 1. Canvas Parameters
- **Height**: By default, the canvas height is set to 6mm (e.g., for plywood). You can adjust this parameter as needed.
- **Size**: The canvas size is dictated by the aluminum extrusion, referenced from the Rhino geometry. Moving the extrusion in Rhino adjusts the canvas size.

## 2. End Effector
The **offset from the end-effector** refers to the height of the pen or sharpie relative to the robot's end-effector. Adjust this parameter to see its impact in the Rhino/Grasshopper environment.

## 3. Reference Images
- **Exercise A**: Uses an image sampler to extract brightness values from a reference image. Follow this [video tutorial](#) to learn how to replace the image with one of your choice.
- **Exercise B**: Uses the Rooster plugin to vectorize raster images. Detailed steps for replacing the image are provided in the exercise.

---

# Visualization Section

Robots have physical and operational limitations, including:
- **Spatial Limitations**: Restrictions due to the robot's operational range.
- **Joint Limitations**: Specific angles beyond which joints cannot move.
- **Singularities**: Situations where multiple joints lose independent control.

The visualization section provides insights into these issues and alerts users when limitations are triggered. For example:
- **File Size Limitations**: Universal Robots have a maximum file size limit, affecting how many targets can be sent at once. An alternative is using FTP with FileZilla. Refer to [this video](#) for instructions on installing and using FileZilla.

Additionally, the visualization tool in Grasshopper allows users to simulate the robot's trajectory. Click **"Visualize Robot Trajectories"** to enable this feature. It is strongly recommended to simulate the movement before sending commands to the physical robot.
