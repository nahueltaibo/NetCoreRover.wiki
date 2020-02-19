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

## Install net core 3.1
1. Create the directory where netcore will be installed
    ```
    mkdir $HOME/dotnet
    ```
1. Download the compressed file from visual studio (use the link bellow or get the latest **Linux ARM64** version from [here](https://dotnet.microsoft.com/download/dotnet-core/3.1))
    ```
    sudo wget https://download.visualstudio.microsoft.com/download/pr/2ea7ea69-6110-4c39-a07c-bd4df663e49b/5d60f17a167a5696e63904f7a586d072/dotnet-sdk-3.1.102-linux-arm64.tar.gz
    ```
1. Uncompress the downloaded file
    ```
    sudo tar zxf dotnet-sdk-3.1.102-linux-arm64.tar.gz -C $HOME/dotnet
    ```
1. Add dotnet to the PATH
    ```
    export DOTNET_ROOT=$HOME/dotnet
    export PATH=$PATH:$HOME/dotnet
    ```
1. Test that dotnet was correctly installed
    ```
    dotnet --version
    ```
