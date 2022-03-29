# Namespaces
A Linux namespace is a kernel construct, which allows for the isolation of an operating system resource, from the perspective of a running process.

## Types
* Mount - isolates the set of filesystem mount points seen by a process in the namespace
* UTS - isolates system identifiers for hostname and NIS domainname
* PID - isolates the process ID number space
* IPC - isolates System V IPC objects, POSIX message queues
* Network - isolates network stack including interfaces, ports net filtering rules etc
* User - isolates set of user IDs and group IDs
* CGroup - isolates view of the cgroup hierarchy root directories

## Creating Namespaces
### Calls
* clone() - clones calling process, placing the child in a new namespace
* unshare() - calling process is removed from existing namespace and placed in a new namespace
* setns() - Calling process is placed into a pre-existing namespace

### Cloning a Process
```
// Clone child process
flags = CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS
child = clone(childFunction, child_stack + STACK_SIZE, flags, &args);
if (child == -1) {
  perror("Parent: main: clone");
  exit(EXIT_FAILURE);
}

// Wait for child to finish
if (waitpid(child, NULL, 0) == -1) {
  perror("Parent: main: waitpid");
  exit(EXIT_FAILURE);
}
```

# Control Groups
A control group is a kernel construct, which allows for limiting access to, and accounting for, the usage of the physical resources of a host system, by a group of processes. It is good practice to limit docker resources to keep containers running smoothly and being good neighbors to other containers running on the same host.

## Cgroup Subsystems
| Subsystem | Purpose                                             |
| --------- | --------------------------------------------------- |
| blkio     | Controls and monitors block I/O operations          |
| devices   | Controls access to system devices                   |
| memory    | Controls and monitors the use of memory             |
| pids      | Sets a limit to the number of processes in a cgroup |
| cpu       | Controls access to cpu cycles                       |
| cpuset    | Pins processes to cpu cores and memory nodes        |

# Managing Privileges
Every program and every user of the system should operate using the least set of privileges necessary to complete the job. By default, Docker runs a container with the processes running as a privileged user. If the container workload does not need any privileges, it is better to run the container as a non-privileged user.

## Running processes as non-privileged users
Create a user in the Docker image and set with the USER instruction. For example in alpine
```
# Create user and group for container
RUN addgroup -g 3000 -S http && adduser -u 3000 -S -G http http

# Set container's user/group
USER http:http
```

## Protecting Container Filesystems
Many exploits come from tampering of filesystem content therefore steps should be taken to prevent this. Containers can be started with a read-only filesystem by using the `--read-only` config flag when using `docker run`. If it is not possible to have the entire filesystem as read-only then a minimal filesystem can be used which reduces the potential attack surface available for compromise.

A container can be built from scratch so that the filesystem only includes exactly what is needed to run the workload. The problem with starting from scratch is that there are is no user or group files to use for non-privileged users. To get around this we can build a container using a multiple build stages.
```
FROM golang:alpine as build

RUN mkdir -p /web/assets

RUN addgroup -S http && adduser -S -G http http
.
.
FROM scratch

COPY --from=build /web /
COPY --from=build /etc/passwd /etc/group /etc/
.
.
USER http:http
ENTRYPOINT ["./httpserv"]
```