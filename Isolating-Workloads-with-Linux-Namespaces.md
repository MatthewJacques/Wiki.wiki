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

