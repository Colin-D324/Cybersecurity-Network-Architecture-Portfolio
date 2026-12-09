# Part 1: Linux Foundations

## Learning Objectives

- Understand what Linux is and its historical origins.
- Understand the relationship between UNIX, GNU, and Linux.
- Understand the purpose and functionality of the Linux kernel
- Understand Linux distributions.
- Become familiar with the Linux command line, terminals, and shells
- Develop the ability to navigate and manipulate the Linux file system.
- Understand basic text manipulation and terminal-based text editors.
- Understand Linux users, groups, and account management.
- Understand file permissions, ownership, and access control.
- Understand Linux processes and how they are managed.
- Understand Linux package management and software installation.

## Prior Knowledge

- As of Part 1, I have little to no prior knowledge about the workings of Linux, operating systems, or network security. With the knowledge I aim to gain, I plan on constructing a home lab primary focused on network security. 

## Concepts Studied
 What is Linux?
- Before Linux came to be what it is today, it originated from something called the UNIX operating system. The UNIX operating system was developed by Ken Thompson and Dennis Ritchie of Bell Laboratories and it was later rewritten in the C programming language to make it more portable and accessible acrost different hardware's. Writing the operating system in C programming language allowed the operating system to contain far less code that had to be tied to a specific processor and made it much easier to adapt across different machines. In September 1983, Richard Stallman would announce the GNU project and would begin development for said project in January of 1984. The GNU term is a recursive acronym for "GNU's Not UNIX" and its objective was to create a completely free and open-source UNIX-like operating system for all to use. Version 1 of this project would then be published in February of 1989 and would lead to many essential components which formed the foundation of free UNIX-like systems. Subsequently, when Linux became available GNU's kernel (the central program of an operating system that acts as a bridge between hardware and software applications) labeled GNU's Hurd was not yet ready for general use.

What is a Kernel and how does it relate back to Linux?
-  A kernel is a vital component of an operating system, it acts as a bridge which allows the hardware to communicate with the software. Without the kernel there would be nothing to manage system resources such as the CPU, memory, and peripheral devices. A complete and working operating systems needs this resource-managing core in addition to the tools and applications people use. If there is no kernel present there wouldn't be anything directing, limiting, and managing hardware resources and thus could result in a failure to perform a task. In the year of 1991 a Finnish student named Linus Torvalds began developing a new kernel as a personal project. This would later be deemed as the Linux Kernel but aside from that Linux was released under the GNU GPL in 1992. To reiterate when Linux was combined with the nearly complete GNU system it would form a completely free operating system referred to as GNU/Linux.

How do I choose a Linux distro and what Linux distro will I be using?
- A Linux distribution also called a distro, combines the Linux kernel with a user space software to produce a usable operating system. When choosing a distro the options vary based off of personal needs and each different distro makes distinct decisions about stability, software freshness, desktop design, and package management. This is important because when choosing a suitable distro to use you must cater to your own needs and select a distro that supports suitable hardware, accounts for your experience level, and what you want the system to accomplish. The main factors that influence the choice to opt-in with a distro is the ease of use, package management, release style, documentation, and long term support. The term release-style describes how a distro delivers major software updates. There are two types of release styles. One being a stable/point release distro in which it publishes updates according to a set schedule and focuses more on predictability, and a rolling-release styled distro which publishes updates more frequently often providing newer updates but at the cost of more frequent changes.
  # Continue here after I learn about the different distros. I will probably choose Ubuntu.











## Sources
- [Linux Journey] (https://labex.io/linuxjourney)
