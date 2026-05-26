Cloud computing - Containers - Docker - Kubernetes

## Definitions

"Containers" is an operating system concept, implemented in Linux since 2006, i.e. relatively new.

It solves a collection of problems that arise when you want to scale services over multiple computers.

"Cloud computing" is a sales pitch that typically describes a service that is distributed over multiple computers.

"Docker" is a commercial business that now focuses on the developer experience of developing, building and running containers.

"Kubernetes" is an open source project that solves the problem of "orchestration" of containers.

## The story

Previously, a 'service' of a networked computer (like a web server) usually operated as a "process" or collection of "processes" (which are operating system things that allow multiple processes to be executing at the same time) on a specific machine. It had some degree of isolation from other things happening on the machine, but for efficiency, as well as sharing cpu, it shared memory and code libraries with other processes. But it didn't share the job particularly well with other machines.

The reason that architecture didn't scale well is for two reasons: the dependency problem of sharing libraries, where processes need to rely on specific versions of certain libraries. e.g. how some websites require a specific php version. And also, the problem of security - processes that can gather root powers can then interfere with other processes.

So the concept of a container evolved as "a process isolated by a few layers around it" that make it more reliable and have less risk of interfering with other containers. Those layers are things like "namespaces" and "control groups".

So now a collection of physical (or virtual!) machines could each have identical containerized services that were mostly guaranteed to work the same and handing off requests to them was much more manageable and reliable.

But ... a single container and its process is rarely enough on its own to provide a real world service. Often you want to run a collection of containers that are networked with each other, but separate from the rest of the containers and the host machine. That collection of containers is called a "stack". For example, a minimal stack for civicrm is a web server and a mysql database server.

Docker was one of the first successful commercialization of the technology, starting in 2013 - it made it easy to build and run containers in stacks, starting in 2013. One of the ways it made it easy was notation - you can define both the container and a stack using a "declarative" notation, i.e. you just tell it what you want without worrying about how to get there. For several years, Docker dominated the container development work and was used in production as well as development.

Docker's solution to the challenge of networking groups of containers ("orchestration") to make a service was called "swarm". But by 2018, an open source project called Kubernetes had overtaken swarm as the accepted "best" option for that part of the problem. Sometime after that, Docker retrenched and has now focused just on the developer experience, not on production hosting.
