As a developers, we all know that without being able to debug the application, we wont get really far...
So this is probably the most important page in this wiki.

### To follow this article you should already have:
* downloaded NetCoreRover source code
* Build the solution without errors
* Published the application to your raspberry pi (using publish-ssh)

### Ok, so to debug your application you should:
1. Open an ssh connection with your raspberry pi (ie: using putty)
1. Go to the folder where NetCoreRover is
1. Run the following command, so the rover starts waiting for a debugger to attach
    ```
    dotnet Rover.Host.dll -debug
    ```
1. Now go to Visual studio
   1. Go to the menu Debug -> Options -> Cross Platform
   1. Press the + to add the ssh settings to connect to your raspberry pi
   1. Press OK to save all changes
   1. Add a breakpoint in Program.cs after the line `Console.WriteLine("Debugger attached.");`
   1. Go to the menu Debug -> Attach to Process
   1. Select connection type: SSH
   1. Select Connection target: <Your raspberry pi connection>
   1. On the Available Processes, double click the dotnet process with name **dotnet Rover.Host.dll** (or similar)
   1. Tick the “Managed (.NET Core for Unix)” box and hit OK.
   1. Visual studio should break at your added breakpoint..

If this doesn't work as straight forward as explained here, please let me know so I update the steps. I think its really important this is easy to follow as without debugging we cant get too far.



