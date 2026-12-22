## What is scaling?
My understanding of scaling is: The act of using more computing resources to complete computing jobs faster. It might be helpful in two way:
- Complete one computing job in less time, for example training a large model in minutes instead of hours or days
- Complete many more computing job in a short amount of time, for example increasing the throughput of an ML end point to serve more requests in a second.

There are two main way to scale:
- Vertical scaling: Using bigger and more powerful hardware, such as increased power, more RAM, faster storage, upgrading GPU
- Horizontal scaling: 
	- More CPUs/GPUs instead of bigger ones
	- Scale up as needed, scale backdown to minimum when it's no longer necessary
Horizontal scaling is more suitable for cloud computing because:
- Shrink or grow the number of nodes based on Loads, Throughput, Latency requirements
- Application never goes offline
- No limit on hardware capacity: can scale up to infinity in theory

Scaling consideration when choosing vendors:
- Can I manually scale? What happens if I only want N instances of a VM
- Can I autoscale? What happens if I want the app to automatically spin up and down based on demand?
- What does latency and cost look like?
- How aggressive is the system at spinning up and down based on my needs?

## Horizontal Scaling --> Containerism
If I scale horizontally, I want the new machine added to be able to be up and running quickly, which mean a few things:
- They should be created fast
- They should have the environment ready to run the inference script

![[ContainerArchitecture.excalidraw|800]]

The container Architecture has the flexibility of Virtual Machines, but has a few advantages:
- Less OS requirements, the same hardware can run more containers than virtual machines
- Abstraction
- Easy deployment based on container runtime

[[docker]] is the most popular Container Runtime.

## Container challenges --> Container Orchestration
Running multiple containers on multiple machines and trying to keep all of them in sync is desirable, but not without challenges: An app might fail or The host might fail itself, so we might want to keep a fleet of containers on hot standby so traffic can be switched over when one goes down. Two of the tools are: Kubernetes and Docker Swarm.


