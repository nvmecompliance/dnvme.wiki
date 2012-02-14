You might be interested in the interrupts as they relate to a test developer. In this case refer to [tvnme interrupts](https://github.com/nvmecompliance/tnvme/wiki/Interrupts). The discussion here is strictly related to the point of view from dnvme.

## General Overview
When an IRQ scheme is activated by calling IOCTL_SET_IRQ, dnvme completely handles the DUT setup by writing the appropriate registers, the setup of the OS, and the registration of a device specific, but common ISR callback handler. Incidentally tnvme's method CtrlrConfig::SetIrqScheme() calls this IOCTL directly. Each IRQ scheme whether it be MSI-single, MSI-multi, MSI-X have unique ways to enabled and mask IRQ's, and thus dnvme abstracts these differences so that a single call to IOCTL_SET_IRQ is all that a user space app would need to do. After a call to IOCTL_SET_IRQ a user can enable the DUT and start issuing commands into the ASQ/ACQ pair. IOCQ's use the existing IRQ scheme after they have been created by sending a Create IOCQ admin cmd into the ASQ and reaping the resulting CE by verifying the DUT successfully created the resource.

The IRQ scheme implemented in this design can best be thought of as an attachment to the polling scheme. The design has to support both polling and IRQ's and so both must work together in cohesion. For this reason alone, one could not reap elements from any CQ within a top-half or bottom-half. The polling scheme dictated that the CE's remain in the CQ until such time they are reaped and the corresponding head-ptr doorbell register is written with the number of CE's reaped. Therefore, in to order to allow cohesion, the mechanics of polling dictated the groundwork to which IRQ's must conform. As a result it may seem like one must still poll CE's from a CQ even if it supports IRQ's. However, this design does enforce the proper operation of IRQ's, and thus improper IRQ support in a DUT will be detectable.

## MSI-X
When a DUT places a CE into any CQ it may have to generate an IRQ, if and only if IRQ's are enabled in the DUT by the MSIXCAP.MXC.MXE bit, and the CQ to which the CE is placed is using IRQ's. At this point an IRQ still won't be generated if the IRQ associated with the CE is masked. The masking can occur globally by MSIXCAP.MXC.FM or individually by the mask bit in the MSI-X table pointed to by MSIXCAP.MTAB.

The mechanism present

