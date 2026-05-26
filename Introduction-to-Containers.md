




"Containers" is an operating system concept, implemented in Linux since 2006, i.e. relatively new.

It solves a collection of problems that arise when you want to scale services over multiple computers.

Previously a 'service' of a networked computer (like a web server) usually operated as a "process" or collection of "processes" (which are operating system things that allow multiple processes to be executing at the same time). So it had some degree of isolation from other things happening on the machine, but for efficiency, as well as sharing cpu, it shared memory and code libraries with other processes.

The reason that doesn't scale well is for two reasons: the dependency problem of sharing libraries, where processes need to rely on specific versions of certain libraries. e.g. how some websites require a specific php version. And also, the problem of security - processes that can gather root powers can then interfere with other processes.

So a container is just a process isolated by a few layers around it that make it more reliable and have less risk of interfering with other containers. Those layers are things like "namespaces" and "control groups".

But a single container and its process is rarely enough on its own to provide a real world service. So often you want to run a collection of containers that are networked with each other, but separate from the rest of the containers and the host machine. That collection of containers is called a "stack". For example, a minimal stack for civicrm is a web server and a mysql database server.

Docker was one of the first successful commercialization of the technology, starting in 2013 - it made it easy to build and run containers, starting in 2013. One of the ways it made it easy was notation - you can define both the container and a stack using a "declarative" notation, i.e. you just tell it what you want without worrying about how to get there.


