# Welcome to the podman-itglab wiki!

Figure 1.1: Container versus operating system differences


![](https://cdn-fiejl.nitrocdn.com/yNfvfiSxoeXhsQRaJFUuQCCZqugXTTRV/assets/images/optimized/rev-a166d94/blog/wp-content/uploads/2020/12/container-vms.jpg)

## Low hardware footprint
Containers use OS internal features to create an isolated environment where resources are managed using OS facilities such as namespaces and cgroups (control groups). This approach minimizes the amount of CPU and memory overhead compared to a virtual machine hypervisor. Running an application in a VM is a way to create isolation from the running environment, but it requires a heavy layer of services to support the same low hardware footprint isolation provided by containers.
## Environment isolation
Containers work in a closed environment where changes made to the host OS or other applications do not affect the container. Because the libraries needed by a container are self-contained, the application can run without disruption. For example, each application can exist in its own container with its own set of libraries. An update made to one container does not affect other containers.
## Quick deployment
Containers deploy quickly because there is no need to install the entire underlying operating system. Normally, to support the isolation, a new OS installation is required on a physical host or VM, and any simple update might require a full OS restart. A container restart does not require stopping any services on the host OS.
## Multiple environment deployment
In a traditional deployment scenario using a single host, any environment differences could break the application. Using containers, however, all application dependencies and environment settings are encapsulated in the container image.
## Reusability
The same container can be reused without the need to set up a full OS. For example, the same database container that provides a production database service can be used by each developer to create a development database during application development. Using containers, there is no longer a need to maintain separate production and development database servers. A single container image is used to create instances of the database service.
Often, a software application with all of its dependent services (databases, messaging, file systems) are made to run in a single container. This can lead to the same problems associated with traditional software deployments to virtual machines or physical hosts. In these instances, a multicontainer deployment may be more suitable.
Furthermore, containers are an ideal approach when using microservices for application development. Each service is encapsulated in a lightweight and reliable container environment that can be deployed to a production or development environment. The collection of containerized services required by an application can be hosted on a single machine, removing the need to manage a machine for each service.
In contrast, many applications are not well suited for a containerized environment. For example, applications accessing low-level hardware information, such as memory, file systems, and devices might be unreliable due to container limitations.

# Introducing Container History
Containers have quickly gained popularity in recent years. However, the technology behind containers has been around for a relatively long time. In 2001, Linux introduced a project named VServer. VServer was the first attempt at running complete sets of processes inside a single server with a high degree of isolation.
From VServer, the idea of isolated processes further evolved and became formalized around the following features of the Linux kernel:
## Namespaces
A namespace isolates specific system resources usually visible to all processes. Inside a namespace, only processes that are members of that namespace can see those resources. Namespaces can include resources like network interfaces, the process ID list, mount points, IPC resources, and the system's host name information.
## Control groups (cgroups)
Control groups partition sets of processes and their children into groups to manage and limit the resources they consume. Control groups place restrictions on the amount of system resources processes might use. Those restrictions keep one process from using too many resources on the host.
## Seccomp
Developed in 2005 and introduced to containers circa 2014, Seccomp limits how processes could use system calls. Seccomp defines a security profile for processes that lists the system calls, parameters and file descriptors they are allowed to use.
## SELinux
Security-Enhanced Linux (SELinux) is a mandatory access control system for processes. Linux kernel uses SELinux to protect processes from each other and to protect the host system from its running processes. Processes run as a confined SELinux type that has limited access to host system resources.
All of these innovations and features focus on a basic concept: enabling processes to run isolated while still accessing system resources. This concept is the foundation of container technology and the basis for all container implementations. Nowadays, containers are processes in the Linux kernel making use of those security features to create an isolated environment. This environment forbids isolated processes from misusing system or other container resources.
A common use case of containers is having several replicas of the same service (for example, a database server) in the same host. Each replica has isolated resources (file system, ports, memory), so there is no need for the service to handle resource sharing. Isolation guarantees that a malfunctioning or harmful service does not impact other services or containers in the same host, nor in the underlying system.

# Describing Linux Container Architecture
From the Linux kernel perspective, a container is a process with restrictions. However, instead of running a single binary file, a container runs an image. An image is a file-system bundle that contains all dependencies required to execute a process: files in the file system, installed packages, available resources, running processes, and kernel modules.
Like executable files are the foundation for running processes, images are the foundation for running containers. Running containers use an immutable view of the image, allowing multiple containers to reuse the same image simultaneously. As images are files, they can be managed by versioning systems, improving automation on container and image provisioning.
Container images need to be locally available for the container runtime to execute them, but the images are usually stored and maintained in an image repository. An image repository is just a service - public or private - where images can be stored, searched, and retrieved. Other features provided by image repositories are remote access, image metadata, authorization, or image version control.
There are many different image repositories available, each one offering different features:
* 	[Red Hat Container Catalog](https://catalog.redhat.com/software/containers/explore/)
* 	[Red Hat Quay](https://quay.io/repository/)
* 	[Docker Hub](https://hub.docker.com/)
* 	[Google Container Registry](https://cloud.google.com/container-registry/)
* 	[Amazon Elastic Container Registry](https://aws.amazon.com/ecr/)

## Managing Containers with Podman
Containers, images, and image registries need to be able to interact with each other. For example, you need to be able to build images and put them into image registries. You also need to be able to retrieve an image from the image registry and build a container from that image.
Podman is an open source tool for managing containers, container images and interacting with image registries. It offers the following key features:
* 	It uses image format specified by the [Open Container Initiative](https://www.opencontainers.org/) (OCI). Those specifications define an standard, community-driven, non-proprietary image format.
* 	Podman stores local images in local file-system. Doing so avoids unnecessary client/server architecture or having daemons running on local machine.
* 	Podman follows the same command patterns as the Docker CLI, so there is no need to learn a new toolset.
* 	Podman is compatible with Kubernetes. Kubernetes can use Podman to manage its containers.

# Overview of Kubernetes and OpenShift
### Objectives
After completing this section, students should be able to:
* 	Identify the limitations of Linux containers and the need for container orchestration.
* 	Describe the Kubernetes container orchestration tool.
* 	Describe Red Hat OpenShift Container Platform (RHOCP).

# Limitations of Containers

### Containers provide an easy way to package and run services. As the number of containers managed by an organization grows, the work of manually starting them rises exponentially along with the need to quickly respond to external demands.
### When using containers in a production environment, enterprises often require:
* 	Easy communication between a large number of services.
* 	Resource limits on applications regardless of the number of containers running them.
* 	Responses to application usage spikes to increase or decrease running containers.
* 	Reaction to service deterioration.
* 	Gradual roll-out of new release to a set of users.

### Enterprises often require a container orchestration technology because container runtimes (such as Podman) do not adequately address the above requirements.

# Kubernetes Overview
Kubernetes is an orchestration service that simplifies the deployment, management, and scaling of containerized applications.
The smallest unit manageable in Kubernetes is a pod. A pod consists of one or more containers with their storage resources and IP address that represent a single application. Kubernetes also uses pods to orchestrate the containers inside it and to limit its resources as a single unit.
## Kubernetes Features
### Kubernetes offers the following features on top of a container infrastructure:
Service discovery and load balancing
Kubernetes enables inter-service communication by assigning a single DNS entry to each set of containers. This way, the requesting service only needs to know the target's DNS name, allowing the cluster to change the container's location and IP address, leaving the service unaffected. This permits load-balancing the request across the pool of containers providing the service. For example, Kubernetes can evenly split incoming requests to a MySQL service taking into account the availability of the pods.
### Horizontal scaling
Applications can scale up and down manually or automatically with a configuration set, with either the Kubernetes command-line interface or the web UI.
### Self-healing
Kubernetes can use user-defined health checks to monitor pods to restart and reschedule them in case of failure.
### Automated rollout
Kubernetes can gradually roll updates out to your application's containers while checking their status. If something goes wrong during the rollout, Kubernetes can roll back to the previous iteration of the deployment.
### Secrets and configuration management
You can manage the configuration settings and secrets of your applications without rebuilding containers. Application secrets can be user names, passwords, and service endpoints, or any configuration setting that must be kept private.
### Operators
Operators are packaged Kubernetes applications that also bring the knowledge of the application's lifecycle into the Kubernetes cluster. Applications packaged as Operators use the Kubernetes API to update the cluster's state reacting to changes in the application state.
## OpenShift Overview
Red Hat OpenShift Container Platform (RHOCP) is a set of modular components and services built on top of a Kubernetes container infrastructure. RHOCP adds the capabilities to provide a production PaaS platform such as remote management, multitenancy, increased security, monitoring and auditing, application life-cycle management, and self-service interfaces for developers.
Beginning with Red Hat OpenShift v4, hosts in an OpenShift cluster all use Red Hat Enterprise Linux CoreOS as the underlying operating system.
## OpenShift Features
### OpenShift adds the following features to a Kubernetes cluster:
Integrated developer workflow
RHOCP integrates a built-in container registry, CI/CD pipelines, and S2I, a tool to build artifacts from source repositories to container images.
Routes
Easily expose services to the outside world.
Metrics and logging
Include built-in and self-analyzing metrics service and aggregated logging.
Unified UI
OpenShift brings unified tools and a UI to manage all the different capabilities.