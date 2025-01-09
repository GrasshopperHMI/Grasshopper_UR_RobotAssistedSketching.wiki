This section provides detailed steps for using the Grasshopper definitions effectively.

> [!IMPORTANT]  
> Many components in the Grasshopper definitions reference Rhino geometry. It is strongly recommended to use both assets in tandem to ensure proper functionality.

## Structure of Grasshopper Definitions
The Grasshopper definitions are divided into five main sections:

<img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Images/IMG_GrasshopperOverall.png" alt="drawing" width="700"/>


### **Section 1**: Design Parameters
This section sets up design parameters related to the robotic system, specifically for the Universal Robot. It includes configuration of the **end-effector**, which is the tool or device attached to the robot's arm used for performing tasks (e.g., a pen or sharpie for sketching).

### **Section 2**: Task Planning
Here, you define the tasks you want the robot to perform. This involves converting task sequences into a series of target planes.

### **Section 3**: Target Compilation with Home Position
This section compiles the target planes and sets up the robot's home position. The home position is typically a safe configuration where the robot can easily change its end-effector or retrieve the built artifact safely.

### **Section 4**: Communication with the Physical Robot
This section deals with methods for sending commands to the robot. Options include transmitting commands via internet protocol (IP) or exporting robot-specific code (e.g., manufacturer-specific file formats) that can be uploaded to the robot later.

### **Section 5**: Visualization
The final section provides real-time feedback to users, indicating potential issues like operational range violations or limitations in file size for Universal Robots. It also offers tools to simulate robot movements before executing commands on the physical robot.

   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Images/IMG_ActivateAnimation.png" alt="CanvasGeometry01" width="500"/>

> [!WARNING]  
> As a rule of thumb, leave **Sections 3** and **5** unchanged unless you have domain expertise.

## Best Practice

Always lock the Grasshopper solver before opening any Grasshopper file to prevent unintended operations or heavy computations that might occur during file loading. To lock the solver:

**Solution A**
1. Open Grasshopper.
2. Go to the `File` menu and select `Preferences`.
3. Under the `Solver` tab, check the option for Disable Solver on Open.

**Solution B**
1. Press `Ctrl+Shift+Q` to manually lock the solver before opening a file.

This ensures a safer and smoother workflow, especially when working with robotic control or computationally intensive tasks.

## Interacting with Design Parameters

Several design parameters have been set up to allow user interaction:

### Canvas Parameters
- **Height**: By default, the canvas height is set to 6mm (e.g., for plywood). You can adjust this parameter as needed.
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Videos/Vid_CanvasGeometry.gif" alt="CanvasGeometry01" width="500"/>


- **Size**: The canvas size is dictated by the aluminum extrusion, referenced from the Rhino geometry. Moving the aluminium extrusion in Rhino adjusts the canvas size.
   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Videos/Vid_CanvasGeometry02.gif" alt="CanvasGeometry02" width="500"/>


### End Effector 
The **offset from the end-effector** refers to the height of the pen or sharpie relative to the robot's end-effector. Adjust this parameter to see its impact in the Rhino/Grasshopper environment.

   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Videos/Vid_EndEffectorDesignParameter.gif" alt="EndEffectorDesignParameter" width="500"/>

### Reference Images
- [Exercise A](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/GrasshopperFiles/GH_UR_RoboticAssistedSketchingWithImageSampler.gh): Uses an image sampler to extract brightness values from a reference image. Follow this [video tutorial](https://www.youtube.com/watch?v=lzEvzS_YEc0) to learn how to replace the image with one of your choice.
- [Exercise B](https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/GrasshopperFiles/GH_UR_RoboticAssistedSketchingWithRooster_Basic.gh): Uses the Rooster plugin to vectorize raster images. Detailed steps for replacing the image are outlined in the exercise.

   <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Images/IMG_RasteriseWithRooster.png" alt="Rooster" width="500"/>

## Visualization Section
| Purpose | Description | Link / URL / Image / Gif |
|----------|----------|----------|
| Alert system   | Robots have physical and operational limitations. On the other hand, UR robots have a file size limitations, which can restrict the number of targets that can be sent to the robot in a single operation. To overcome the file size limitation, you can use FTP with FileZilla to transfer the robot's target files. For a step-by-step guide, refer to [this video](https://www.youtube.com/watch?v=reSI5YjHkCU) on installing and using FileZilla. We also embedded a visualization algorithm in the Grasshopper definition to inform you when these limitations are triggered  |    <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Videos/Vid_TooMuchTargets.gif" alt="drawing" width="500"/>|
| Visualize Robot Motion    | The visualization tool in Grasshopper allows users to simulate the robot's trajectory. Click **"Visualize Robot Trajectories"** to enable this feature. It is strongly recommended to simulate the movement before sending commands to the physical robot. | <img src="https://github.com/LoyWeiWin/Grasshopper_UR_RobotAssistedSketching/blob/main/Assets/Images/IMG_ActivateAnimation.png" alt="Animation" width="500"/>|



   