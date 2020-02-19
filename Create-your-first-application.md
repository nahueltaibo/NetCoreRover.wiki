In this page we'll describe:
* How to create your first net core application on the development computer
* How to publish it to the Raspberry pi
* How to run it on the Raspberry pi

## Create your first application
1. Open Visual Studio 2019 Community Preview
1. Create a new Net Core Console Application
1. Run it as is, to see the console output and check it works on the Windows box
1. Edit the *.csproj file and add the following content (We will [dotnet-publish-ssh](https://github.com/albekov/dotnet-publish-ssh) to publish to the raspberry pi)
    ```
    <ItemGroup>
        <DotNetCliToolReference Include="DotnetPublishSsh" Version="0.1.0" />
    </ItemGroup>
    ```
## Publish to your Raspberry Pi

1. On the Package Management Console run the following commands
    ```
    dotnet restore
    cd <your project folder>
    dotnet publish-ssh
    ```
    You should see the output of the publish-ssh tool

1. Run the publish command
    ```
    dotnet publish-ssh --ssh-host raspberryPiHostName --ssh-user pi --ssh-password secretPassword --ssh-path /home/pi/dev/projectName
    ```
  
