# Magnetic & Medical Robotics Lab Wiki

Welcome to the Magnetic & Medical Robotics Lab Wiki!

The Magnetic & Medical Robotics Lab Wiki is part of a Git repository on GitHub dedicated for the purpose of hosting the lab wiki. Every GitHub repository comes with a wiki and the `lab-wiki` repository is simply an empty repository in which we are utilizing only the wiki feature to host this wiki.

This Home page acts as the wiki's table of contents and every wiki page should have a `Home` link at the top to return here. As an additional navigation option, GitHub displays a breadcrumb trail above each page. Clicking on an item in the trail will allow you to browse the directory structure of the wiki and open desired wiki pages directly.

If you're a new student, please read and follow the onboarding page:

- [Onboarding](https://github.com/mmrobotics/Lab-Wiki/wiki/Onboarding)

Please see [How to Edit this Wiki](https://github.com/mmrobotics/Lab-Wiki/wiki/Editing_the_Wiki) for instructions on contributing to the wiki. The [GitHub documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content) also has more information about using a wiki. The [Lab Wiki TODO List](https://github.com/mmrobotics/Lab-Wiki/wiki/Todo) contains a list of to-do items for the wiki itself. **Please keep this list up to date.**

---
## Lab Policies, Standards, and Procedures

- [Onboarding](https://github.com/mmrobotics/Lab-Wiki/wiki/Onboarding)
- [Lab Computer Management Policies](https://github.com/mmrobotics/Lab-Wiki/wiki/Lab_Computer_Management_Policies)
- [Git Standards](https://github.com/mmrobotics/Lab-Wiki/wiki/Git_Standards)
- [Lab Network Drive (Group Drive)](https://github.com/mmrobotics/Lab-Wiki/wiki/Lab_Network_Drive)
- [Defending your research](https://github.com/mmrobotics/Lab-Wiki/wiki/Defending_Your_Research)
- [Offboarding](https://github.com/mmrobotics/Lab-Wiki/wiki/Offboarding)

---
## Necessary Skills

### All Lab Members

- [How to Edit this Wiki](https://github.com/mmrobotics/Lab-Wiki/wiki/Editing_the_Wiki)
- [LaTeX Syntax](https://github.com/mmrobotics/Lab-Wiki/wiki/Latex)
- [Markdown Syntax](https://github.com/mmrobotics/Lab-Wiki/wiki/Markdown)
- [Git](https://github.com/mmrobotics/Lab-Wiki/wiki/Git)
    - [Git Cheatsheet](necessary_skills/Atlassian_Git_Cheatsheet.pdf)
    - [Pro Git Reference Textbook](necessary_skills/Pro_Git.pdf)
    - [Using Git with the SSH Protocol](https://github.com/mmrobotics/Lab-Wiki/wiki/Using_Git_with_SSH)

### Most Lab Members

#### Computer Science Skills
- [Linux](https://github.com/mmrobotics/Lab-Wiki/wiki/Linux)
    - [Linux for Beginners Book](necessary_skills/Linux_for_Beginners.pdf)
    - [Linux Command Line Cheat Sheet](necessary_skills/Linux_Command_Line_Cheat_Sheet.pdf)
    - [Linux Administration Book](necessary_skills/Linux_Administration.pdf)
    - [Computer Science from the Bottom Up Book](necessary_skills/Computer_Science_from_the_Bottom_Up.pdf)
- [C/C++ Programming Language](https://github.com/mmrobotics/Lab-Wiki/wiki/C_and_Cpp)
- [CMake](https://github.com/mmrobotics/Lab-Wiki/wiki/CMake)
    - [Professional CMake Reference Textbook](necessary_skills/Professional_CMake_11th_Edition.pdf)
- [Python](https://github.com/mmrobotics/Lab-Wiki/wiki/Python)
- [Qt Application Framework and Qt Creator](https://github.com/mmrobotics/Lab-Wiki/wiki/Qt)
- [Doxygen](https://github.com/mmrobotics/Lab-Wiki/wiki/Doxygen)
- [ROS](https://github.com/mmrobotics/Lab-Wiki/wiki/ROS)

#### Magnetics Skills
- [Working with Strong Magnets](https://github.com/mmrobotics/Lab-Wiki/wiki/Working_with_Strong_Magnets)

---
## Useful Resources

- [Adobe Illustrator](https://github.com/mmrobotics/Lab-Wiki/wiki/Adobe_Illustrator)
- [Visual Studio Code](https://github.com/mmrobotics/Lab-Wiki/wiki/Visual_Studio_Code)
- [Eigen Linear Algebra Library for C++](https://github.com/mmrobotics/Lab-Wiki/wiki/Eigen_Library)
- [OpenCV Computer Vision Library](https://github.com/mmrobotics/Lab-Wiki/wiki/OpenCV)
- [Ansys Maxwell](https://github.com/mmrobotics/Lab-Wiki/wiki/Ansys_Maxwell)
- [SNOPT 7 - Sparse Nonlinear Optimization Library](https://github.com/mmrobotics/snopt7)

---
## Lab Custom Software Libraries

- [libmatlab](https://github.com/mmrobotics/libmatlab)
    - A collection of libraries of MATLAB functions useful for robotics and magnetics applications.
- [RoboticsFramework](https://github.com/mmrobotics/roboticsframework) **(Linux Only**)
    - A ROS-like, single-process robotics framework for [C++](https://github.com/mmrobotics/Lab-Wiki/wiki/C_and_Cpp) based on top of the [Qt Application Framework](https://github.com/mmrobotics/Lab-Wiki/wiki/Qt) and Qt's signal-slot features
    - Can be used in conjunction with [ROS](https://github.com/mmrobotics/Lab-Wiki/wiki/ROS) within a ROS node
    - Components can be selectively built and installed so you can use only what is needed and avoid installing unnecessary dependencies
    - Contains the following functionality:
        - The Robotics Toolbox, a collection of types and functions for linear algebra and mathematical operations in robotics
        - A collection of utility classes for timing, threading, optimization, signal processing and filtering, and magnetics
        - ROS-like message passing between objects (in the same process), "real-time" data visualization, and data recording
        - Robot and hardware implementations (Yaskawa Motoman robot arm, SAMM, Space Explorer 3D Mouse)
        - A framework for writing and managing control loops and controllers
        - Computer vision workflows built on top of [OpenCV](https://github.com/mmrobotics/Lab-Wiki/wiki/OpenCV) including a substantially featured computer vision GUI, camera calibration workflows, support for ROI's and ROI servoing, and camera drivers (Flea3)

---
## Lab Equipment

**Robots**

- [Yaskawa Motoman MH5 6-DOF Robot Arm](https://github.com/mmrobotics/Lab-Wiki/wiki/Yaskawa_Motoman_MH5_Robot_Arm)
- [Universal Robots UR5e 6-DOF Robot Arm](https://github.com/mmrobotics/Lab-Wiki/wiki/UR5e)

**Robot End-Effectors**

- [SAMM - Spherical-Actuator-Magnet Manipulator](https://github.com/mmrobotics/Lab-Wiki/wiki/SAMM)
- [JIMEE - Junk Immobilizing Magnetic End Effector](https://github.com/mmrobotics/Lab-Wiki/wiki/JIMEE)

**DAQ Cards**

- [Sensoray 826 (s826) PCIe Data Acquisition Card](https://github.com/mmrobotics/s826-daq)
- [Sensoray 626 (s626) PCI Data Acquisition Card](https://github.com/mmrobotics/s626-daq) (**This device is EOL, prefer using the s826 above**)
- [Advantech PCI-1724U Analog Output PCI Card](https://github.com/mmrobotics/docs-pci-1724u) (**This device provides analog output channels only**)

**Cameras**

- [Flea 3 Camera](https://github.com/mmrobotics/Lab-Wiki/wiki/Flea3_Camera)
- [Basler Camera](https://github.com/mmrobotics/Lab-Wiki/wiki/Basler_Camera)

**Magnetics**

- [Magnetic Sensors](https://github.com/mmrobotics/Lab-Wiki/wiki/magnetic_sensors)
- [Helmholtz Coils](https://github.com/mmrobotics/Lab-Wiki/wiki/Helmholtz_Coils)
- [Omnimagnet Manipulation System](https://github.com/mmrobotics/Lab-Wiki/wiki/Omnimagnet_Manipulation_System)

**Haptics**

- [SensAble Phantom Omni](https://github.com/mmrobotics/Lab-Wiki/wiki/Phantom_Omni)
- [Utah Magnetic Haptic Device](https://github.com/mmrobotics/Lab-Wiki/wiki/umhd)

**3D Printers**

- [Bambu 3D Printers](https://github.com/mmrobotics/Lab-Wiki/wiki/Bambu_3D_Printers)

**Miscellaneous**

- [Motors, Drivers, and Inductive Loads](https://github.com/mmrobotics/docs-motors-and-inductive-loads)
- [Discrete Electronic Components](https://github.com/mmrobotics/docs-discreter-electronic-components)
- [ATI Force/Torque Sensors](https://github.com/mmrobotics/Lab-Wiki/wiki/ATI_FT_Sensors)
- [NDI Polaris Spectra](https://github.com/mmrobotics/Lab-Wiki/wiki/NDI_Polaris_Spectra)
- [SpaceExplorer 3D Mouse](https://github.com/mmrobotics/Lab-Wiki/wiki/SpaceExplorer_3D_Mouse)

---
## Logistical

- [Lab Wiki TODO List](https://github.com/mmrobotics/Lab-Wiki/wiki/Todo)