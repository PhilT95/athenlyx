# Code-Server setup guide on AlmaLinux 10

This article guides you through a tested steps to get your own instance of Code-Server running in a secure way. It also teaches you how to install plugins and connect other useful tools.

## Requirements

Before you can start installing and setting up a Code-Server, please make sure that you got everything listed below:

- [x] An AlmaLinux 10 system with
    - [X] with at least 2 cores
    - [X] with at least 30 GB of free storage
    - [X] with at least 3 GB of free RAM
- [X] Root access to the system
- [X] SSH access to the system
- [X] Optional: A way to restrict access to the Code-Server web interface, like access through VPN or Zero Trust

!!! warning "Potential risk"

    Since VS Code comes with direct shell access, so does the Code-Server. Therefore the container the Code-Server runs in has to be secured properly. It is also recommended to not run any critical services or host sensitive data on the same machine.

## Setup

### Preparing the system
