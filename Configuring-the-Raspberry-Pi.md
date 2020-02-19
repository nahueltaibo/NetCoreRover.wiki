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

## Install net core 2.2

1. Install required dependencies
    ```
    sudo apt-get install curl libunwind8 gettext
    ```
1. Download netcore 
    ```
    wget https://download.visualstudio.microsoft.com/download/pr/18738093-b024-4353-96c2-4e1d2285a5e4/5e86ebbca79e71486aa2b18af0214ae9/dotnet-sdk-2.2.207-linux-arm64.tar.gz
    ```
1. Create the directory for netcore
    ```
    mkdir -p $HOME/dotnet
    ```
1. Uncompress netcore download to the created directory
    ```
    tar zxf dotnet-sdk-2.2.207-linux-arm64.tar.gz -C $HOME/dotnet
    ```
1. Add required netcore environment variables
    ```
    export DOTNET_ROOT=$HOME/dotnet 
    export PATH=$PATH:$HOME/dotnet
    ```

1. Edit the ~/.bashrc file and add `:$HOME/dotnet` to the end of the existing PATH statement. If no PATH statement is included, add a new line with export `PATH=$PATH:$HOME/dotnet`.
