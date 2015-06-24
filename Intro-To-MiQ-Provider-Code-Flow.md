# Introduction to the MiQ Provider code flow.

# What's a Provider

The term _Provider_ refers to the MiQ interface to an External Management Systems (EMS).
MiQ has Provider support for multiple EMSs

* VMWare VSphere
* OpenStack
* RHEV
* _others...._

# This document describes the code flow for the MiQ **RHEVm** provider.

# The RHEVm Provider manages MiQ Provider Events.

* **Workers** - MiQ is implemented by multiple Workers. Workers run as processes on the MiQ Appliance. Different Workers handle different functions.
* **Events** - Events are messages passed between MiQ workers. Events are implemented via database storage and not a message a formal message queues or mailboxes inter-process communication (IPC)

Events are 

passing 