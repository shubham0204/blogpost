---
title: Processes and Threads in the Linux Kernel
tags:
  - "#programming"
---

We create platform threads using Thread.ofPlatform() in Java. But how does the JVM (at least the OpenJDK implementation) create threads in the operating system?

From OpenJDK 21 onwards, Java offers two types of threads, platform threads and virtual threads (introduced via Project Loom). Each platform thread maps to a single kernel thread in the operating system (1:1 mapping) and can be used for CPU-intensive tasks. Virtual threads are lighter, managed by the JVM and are used for blocking tasks (ex. network calls). Multiple virtual threads are mapped to a pool of platform threads AKA carrier threads (M:N mapping).

OpenJDK running on Linux uses the POSIX threads (pthreads) library to create a thread and attaches it to the upper java.lang.Thread instance.

A natural question arises, is the count of java.lang.Thread(s) created in the JVM bound by the number of logical processors in the system, as the JVM maps each platform thread to a kernel thread.

OpenJDK does not impose such a limit on the number of platform threads that can be created. The Linux kernel can handle a pool of threads whose size is greater than the number of logical processors and that's how the kernel's scheduler comes into play. 

We explore how a process and a thread are viewed and scheduled from the kernel's perspective. Follow-up question: How does the pthreads library create a kernel thread (the term 'kernel thread' will also loosen up here)?