<h1 align="center">
  <a href="#"> Dobot Magician </a>
</h1>

<p align="center">
  <a href="https://github.com/MauroDeBruyn/dobotMagician">
    <img alt="MauroDeBruyn - tempateProject" src="https://img.shields.io/static/v1?label=MauroDeBruyn&message=temlateProject&color=purple&logo=github"></a>
  </a>

  <img alt="Stars" src="https://img.shields.io/github/stars/MauroDeBruyn/dobotMagician?style=social">
  
  <a href="https://github.com/MauroDeBruyn/REPO-NAME">
    <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/MauroDeBruyn/dobotMagician">
  </a>
</p>

![Project Banner](./resources/media/banner.png)

<h4 align="center"> 
   Status: 🚧 Work In Progress <!--✅ Completed-->
</h4>

<p align="center">
 <a href="#about">About</a> •
 <a href="#installation">Installation</a> • 
 <a href="#gettingstarted">Getting Started</a> •  
 <a href="#codesnippets">Code Snippets</a> • 
 <a href="#functions">Functions</a> • 
 <a href="#contributors">Contributors</a>
</p>

---

## 🧭 About <a name="about"></a>
This project provides documentation and examples for controlling the DOBOT Magician through the Python API using DobotStudio.

It includes an overview of the available `dType` functions, their parameters, return values, and practical usage examples.

The documentation is based on the API information available in DobotStudio and is intended to make the functions easier to understand and use in Python projects.

---

## ⚙️ Installation <a name="installation"></a>

Installing DobotStudio
1. Go to dobot-robots.com/service/download-center.
2. Use filters on the left side of the screen to find the software (Products: Magician | Data Type: Control Software).
3. You should find DobotStudio (DOBOT Magician) v1.9.4. Download this file.
4. Unzip and install .exe file.
5. You should get promped to install a driver, please install this driver. 
6. Complete the installation.

> If no COM port shows up or the robotarm is not recognised please make sure the driver is installed.
Alternative website: silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers

---

## Getting Started <a name="gettingstarted"></a>

Open Dobot Studio to get started. If the application does not appear, open its default installation folder and launch it from there.

The numbered sections below correspond to the labels in the screenshot.

1. **Open the scripting interface**  
   Select the **Script** option to program the robot using Python.

2. **Create or open a script**  
   The scripting interface opens with example code. Use the file controls in the top-left corner to create a new script or open an existing one.

3. **Connect the robot**  
   Select the correct COM port in the top-left corner, then click **Connect**.

4. **Run and stop a script**  
   Once the robot is connected, the **Start** and **Stop** buttons become available. Use these buttons to run or stop your script.

5. **Move the robot manually**  
   Use the operation panel on the right side of the screen to position the robot arm and read its coordinates.

6. **Home the robot**  
   Before running a script, use the **Home** button in the top-right corner to move the robot to its home position. Make sure the robot has enough clear space to complete the homing movement.

7. **Locate the emergency stop**  
   Locate the emergency stop control in the top-right corner before running a script.

8. **View and clear errors**  
   Check the error panel for messages, such as an error caused by attempting to move the robot outside its working range. Resolve the cause before clearing the error and homing the robot again.

![image](./resources/media/homeScreen.png)
![image](./resources/media/scriptScreen.png)

---

## Code Snippets <a name="codesnippets"></a>

These examples introduce basic robot movements, sensors, and conveyor belt control. Start with the individual components to understand how they work, then explore the color-sorting example to see how they can work together.

- [Basic Movement](./firmware/basicMovement.py)
- [Color Sensor](./firmware/colorSensor.py)
- [Conveyor Belt](./firmware/conveyorbelt.py)
- [Infrared Sensor](./firmware/infraredSensor.py)
- [Color Sorting](./firmware/colorSort.py)

---
## Functions <a name="functions"></a>

You can find function descriptions, parameters, and return values directly in Dobot Studio.

Use the panel on the left side of the screen to search for a function. Click the **?** icon next to a function to view its documentation, including its syntax and usage.

---

## 🤝 Contributors <a name="contributors"></a>
- **Mauro De Bruyn** – Author / Student – [GitHub](https://github.com/MauroDeBruyn)  
