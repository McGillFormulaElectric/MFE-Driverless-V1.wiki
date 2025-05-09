# Telemetry Logging and Visualization

A critical aspect of developing for Driverless is logging and visualizing real-time data from either physical sensors or the simulation. MFE Driverless utilizes a combination of [Foxglove](https://foxglove.dev/download) and an open WebSocket within our Docker containers to visualize data coming from our ROS2 DDS. The following page describes the procedure required to set this up on your computer, and a routine to boot up the setup quickly for efficient testing.

## Prerequisites

- [Foxglove](https://foxglove.dev/download) for your OS of choice
- Docker ([Docker Desktop](https://docs.docker.com/desktop/)/Docker CLI)
- `MFE-Driverless-V1` cloned in your local environment

## How Telemetry Works

Conventionally, ROS2 is developed using Ubuntu/Linux with `RViz` and `OSRF` toolkits. However, to remain OS-agnostic, we use Docker containers with a fresh Ubuntu environment such that ROS2 code can run on any OS environment. In each of our Docker containers already includes `apt-get install` lines that install the necessary WebSocket packages for Foxglove to *look into* the Docker containers. The Dockerfile will then open a port and the **bridging scripts** for the socket to open up. Our Docker containers are configured to work on your computer's host network, therefore, any running ROS2 instance in a Docker container will also be running on your OS's local network environment. This allows ROS2's DDS layer to transport information to Foxglove for telemetry. The following diagram visualizes the full process:

![Foxglove with Docker](https://github.com/user-attachments/assets/7fe5a2db-96f1-4eb2-a085-d621416d3f44)

## Setup

(TBD)
