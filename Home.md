dnvme is the kernel component of the NVMe Compliance Test Suite. The user space application [tnvme](https://github.com/nvmecompliance/tnvme/wiki) wires up components within dnvme to create various compliance test cases. 

dnvme is not the [nvme driver](http://git.infradead.org/users/willy/linux-nvme.git) embedded within the Linux kernel. These 2 separate code bases target different audiences and greatly differ in the support they offer to a user space application. Some of the major differences can be summarized as follows:

**dnvme driver**  
1) Allows sending illegal commands and allows creating illegal states to verify proper hardware error code generation.  
2) Supports every feature of the NVMe specification.  
&nbsp;&nbsp;&nbsp;&nbsp;a) Meta data support.  
&nbsp;&nbsp;&nbsp;&nbsp;b) All Admin and NVM command set commands.  
&nbsp;&nbsp;&nbsp;&nbsp;c) Allows using MSI, MSI-X, and polling for reaping CE's from IOCQ's.  
3) Opens kernel level resources like queues and memory facilitating maximum visibility for debugging support.  
4) Doesn't do anything automatically, must be specifically instructed by a user space application.  
5) Allows situations which could crash the kernel, an undesirable side affect as a result of allowing maximum interaction with user space applications.  
&nbsp;&nbsp;&nbsp;&nbsp;a) Mostly this is alleviated by the implementation of tnvme's framework to guide test development.  
6) Promotes functionality over speed, it is less efficient to allow maximum versatility.

**nvme driver**  
1) Prevents sending illegal commands and disallows creating illegal states to hardware.  
2) Currently, as of 1/18/2012, it doesn't support certain features of the NVMe specification.  
&nbsp;&nbsp;&nbsp;&nbsp;a) Discontiguous memory to back an IOQ.  
&nbsp;&nbsp;&nbsp;&nbsp;b) Meta data support.  
&nbsp;&nbsp;&nbsp;&nbsp;c) MSI interrupt support.  
3) Purposely hides kernel level constructs like queues and contiguous memory and thus it may not allow detailed debugging.  
4) Automates sending commands and reaping CE's from queues on behalf of a user space applications.  
5) Safe guards any application from kernel level catastrophic actions.  
6) Targets maximum efficiency and speed for greater throughput.

Dnvme logic is platform specific and targets Linux kernel versions based on 2.6.35. It has been developed on Ubuntu distributions only. However, the driver design is generic and should support other Linux kernel versions by changes in the required kernel API's. Additionally, tnvme could be used without modifications on other platforms if one were to implement the IOCTL's within dnvme on those other platforms.

Dnvme is a test driver with a goal to verify hardware compliance against a written set of specifications. Functionality, not speed, was the main target for the driver. It was seen that satisfying both speed and functionality could not be addressed simultaneously in all aspects of this design. Thus when a decision had to be made as to which one to choose, functionality always won. As a result we ended up making dnvme driver a character driver rather than a block driver with an advanced range of IOCTL's to improve user space control required for testing.

# Your Workflow
1) Learn git; find a tutorial  
2) [Create an account](https://github.com/plans) on github  
3) [Fork repos(s)](http://help.github.com/fork-a-repo) of interest  
&nbsp;&nbsp;&nbsp;&nbsp;a) After forking, clone the repo(s) on a local machine.  
4) Modify code, commit, and push to the local repo(s); normal git usage.  
5) [Contribute](http://help.github.com/send-pull-requests) your logic to the mainline github repo(s)  

# Introduction
[Design] (https://github.com/nvmecompliance/dnvme/wiki/Design)  
[Coding Standards] (https://github.com/nvmecompliance/dnvme/wiki/Coding-Standards)  

# Jump In
[Compiling] (https://github.com/nvmecompliance/dnvme/wiki/Compiling)  

# General Architectural Details
[Interrupts](https://github.com/nvmecompliance/dnvme/wiki/Interrupts)  
 