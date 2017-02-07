## Description

BoxBlue is a localized IoT device which enables distributed computing through Bluetooth communication with a host device, such as a Android mobile phone. 

## Architecture

### Box

Cluster of X Raspberry Pis where X is a number to be determined. The cluster is connected serially (most likely through USB). The Box will receive instructions from the Host device through Bluetooth and it will be distributed among the Raspberry Pis.

### Host

The Host will be a library for Android applications that any application developer can use to speed up no server processing for their mobile applications. If time permits, we will "hack" the Android OS to automatically send large processing requests to the Box.

## Milestones

1. Develop protocol for transferring data between Host and Box

2. Implement protocol via software for both Host and Box

3. Test software by loading Box software on bluetooth enabled laptop

4. Put together physical Box using Raspberry Pis

5. Test software by loading Box software on physical Box

6. Replace library for host with a modified Android OS