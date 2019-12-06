## Installing Raspbian
   The official Raspberry Pi website has detailed information on how to install Raspbian. [Please follow those steps](https://www.raspberrypi.org/documentation/installation/installing-images/) and see you again once you can connect to your Raspbian Desktop! (or console, if that's what you prefer). 
 
As a note, my development computer is Windows based, so I usually use Etcher to burn the SD cards, as Raspberry Pi recommends.


## Enable SSH
1. Launch Raspberry Pi Configuration from the Preferences menu
2. Navigate to the Interfaces tab
3. Select Enabled next to SSH
4. Click OK


## Enable VNC server (optional)
1. Launch Raspberry Pi Configuration from the Preferences menu
2. Navigate to the Interfaces tab
3. Select Enabled next to VNC Server
4. Click OK

For other options to do this, Raspberry Pi foundation has a good article on all the ways you can enable SSH. [Please follow those steps](https://www.raspberrypi.org/documentation/remote-access/ssh/)



## Creating a shared folder
   Creating a shared folder is a little more involved step, because of that, the process has its own wiki page, please follow [these steps](Configuring-a-shared-folder-in-Raspberry-Pi)