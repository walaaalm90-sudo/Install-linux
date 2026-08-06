# Installing Linux and Running ROS 2 Humble

## Overview
This project documents the process of installing a Linux environment and setting up ROS 2 Humble for robotics development and testing.

## Installation Process
Linux packages were updated first using the command:

```bash
sudo apt update
```

After updating the system, ROS 2 Humble Desktop was installed using:
```bash
sudo apt install ros-humble-desktop
```

After the installation was completed, the ROS 2 environment was activated using:
```bash
source /opt/ros/humble/setup.bash
```

To make ROS 2 available automatically every time the terminal is opened, the following command was added:
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

Then, the configuration was updated using:
```bash
source ~/.bashrc
```

The ROS 2 installation was verified by checking the ROS distribution:
```bash
echo $ROS_DISTRO
```

The output was:
```bash
humble
```

This confirmed that ROS 2 Humble was successfully installed and configured.

## Problems and Solutions

During the installation process, a network connection problem occurred while downloading ROS packages. The error message was:
```bash
Network is unreachable
```

The problem was caused by Ubuntu attempting to connect through IPv6, while the network connection did not support IPv6.

To solve this issue, IPv4 was forced by creating a new configuration file:
```bash
sudo nano /etc/apt/apt.conf.d/99force-ipv4
```

The following line was added to the file:
```bash
Acquire::ForceIPv4 "true";
```

After applying this modification, the package update process worked correctly and the ROS 2 Humble installation was completed successfully.

Another problem encountered was:
```bash
ros2: command not found
```

This issue occurred because the ROS environment was not activated correctly. It was solved by enabling the ROS environment using:
```bash
source /opt/ros/humble/setup.bash
```
After that, ROS 2 commands worked correctly.

## Testing ROS 2

The ROS 2 system was tested using:
```bash
ros2 doctor
```
The test completed successfully, confirming that ROS 2 Humble was running correctly.

## Result

ROS 2 Humble was successfully installed and configured on Linux. The system is now ready to run ROS commands and develop robotics applications.
