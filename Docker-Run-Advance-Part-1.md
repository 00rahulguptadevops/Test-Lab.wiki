# Docker Run Advanced Part 1

# Docker Networking

This topic defines some basic Docker networking concepts and prepares you to design and deploy your applications to take full advantage of these capabilities.

# Network drivers

* Bridge: 
    The default network driver. If you don’t specify a driver, this is the type of network you are creating. Bridge networks are usually 
    used when your applications run in standalone containers that need to communicate

* Host:
    For standalone containers, remove network isolation between the container and the Docker host, and use the host’s networking directly

* Overlay: 
    Overlay networks connect multiple Docker daemons together and enable swarm services to communicate with each other. You can also use 
    overlay networks to facilitate communication between a swarm service and a standalone container, or between two standalone containers on 
    different Docker daemons. This strategy removes the need to do OS-level routing between these containers

# Create and Manage Bridge Network

## Create docker network

                                       docker network create <network-name>

