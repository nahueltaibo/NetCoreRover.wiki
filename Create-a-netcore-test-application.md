In this page we'll describe:
* How to create your first net core application on the development computer
* How to publish it to the Raspberry pi
* How to run it on the Raspberry pi

## Create your first application
1. Open Visual Studio
1. Create a new Net Core Console Application (ie: MyConsoleApp)
1. Run it as is, to see the console output and check it works on the Windows box
1. Edit the *.csproj file and add the following content (We will [dotnet-publish-ssh](https://github.com/albekov/dotnet-publish-ssh) to publish to the raspberry pi)
    ```
    <ItemGroup>
        <DotNetCliToolReference Include="DotnetPublishSsh" Version="0.1.0" />
    </ItemGroup>
    ```
## Create a publish profile
  You will need to create a publish profile, that is what we will be using to publish to the raspberry pi
1. Right click your project in the Solution Explorer
1. Select Publish
1. In the publish target select *Folder* and press publish
1. In the Publish screen press the *Configure...* link
1. In the Profile settings popup select:
   1. **Configuration:** Debug|Any CPU
   1. **Target Framework:** netcoreapp2.2
   1. **Deployment Mode:** Framework Dependent
   1. **Target Runtime:** linux-x64 (We will change this later to linux-arm)
   1. **Target Location:** leave it as is, we wont use that anyway
1. Press **Save** to create the profile
1. Open your project folder\Properties\PublishProfiles\*<your publish profile>*.pubxml
1. Manually change the RuntimeIdentifier from **linux-x64** to **linux-arm** (We need to do this manually as Visual Studio 2017 doesn't support it out of the box)



## Publish to your Raspberry Pi

1. On the Package Management Console run the following commands
   - `dotnet restore` To restore the nuget packages and tools
   - `cd MyConsoleApp` To get to the folder were the MyConsoleApp.csproj file is
   - `dotnet publish-ssh` To check that the ssh-publish tool is was correctly installed. This should show in console the output of the publish-ssh tool

1. Run the publish command
    ```
    dotnet publish-ssh --ssh-host raspberrypi --ssh-user pi --ssh-password raspberry --ssh-path /home/pi/dev/MyConsoleApp
     ```
   Command parameter explanation:
   - **raspberry** is the host name you configured [here](https://github.com/nahueltaibo/NetCoreRover/wiki/Configuring-the-Raspberry-Pi#set-the-host-name-of-your-pi) (raspberrypi is the default)
   - **pi** is Raspberry Pi's username you are using (pi is the default)
   - **raspberry** is the Raspberry Pi user's password
   - **/home/pi/dev/MyConsoleApp** is the path in the Raspberry Pi were you want your application to be publish
