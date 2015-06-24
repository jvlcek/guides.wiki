# Introduction to the MiQ Provider code flow.

# What's a Provider

The term _Provider_ refers to the MiQ interface to an External Management Systems (EMS).
MiQ has Provider support for multiple EMSs

* VMWare VSphere
* OpenStack
* RHEV
* _others...._

# This document describes the code flow for the MiQ **RHEVm** provider.

# The RHEVm Provider manages MiQ Provider _Events_.

* **Events** - Events are messages passed between MiQ workers. Events are implemented via database storage and not a formal message queues or mailboxes inter-process communication (IPC)
* **Workers** - MiQ is implemented by multiple Workers. Workers run as processes on the MiQ Appliance. Different Workers handle different functions.

Provider code _catches_ and _handles_ events.

Events destined for a provider initiate from one of two sources the EMS and the UI.

UI events are the result of a user requesting some information from the EMS via the MiQ
Appliance UI.

EMS events are the result of some EMS activity which the EMS is configured to
asynchronous report. In practice some EMSs do not support asynchronous event
generation and actually need to be polled.

MiQ Event handling is configured in file:

```
vmdb/config/event_handling.tmpl.yml
```

