# Installing Linux
All of our software will eventually run on a small single-board-computer, an [ODROID-XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825), which runs linux and serves as the main controller of the ROVs operations. For development, we can use any debian-based Linux variant (e.g Ubuntu), the ODROID will run however run a lighter version of Ubuntu, called [Lubuntu](http://lubuntu.net/blog/lubuntu-1404-trusty-tahr-released). If you do not have a very powerful machine, you may want to get this distribution as well

There are 2 options for running Linux on your computer
### Through a VM
On Windows you can download either 
[VirtualBox](https://www.virtualbox.org/wiki/Downloads)
 or 
[VMWare Workstation Player](http://www.vmware.com/products/player/playerpro-evaluation.html). Both are free but you may need to sign up for an account for VMWare.


On OSX, only VirtualBox is available. 
[VMWare Fusion] (http://www.vmware.com/products/fusion/fusion-evaluation.html)is available but it is not free :(.
### Dual-Booting
For better performance you can install Linux on your computer alongside your regular OS, but it can be a long process. Backup all your data before you try it.
# Downloading the Code
Follow the Initial Setup instructions on the 
[Git-Workflow Page](https://github.com/uvic-auvic/RedHerring/wiki/Git-Workflow)

# Installing ROS
Open a terminal and navigate to the loaction where your code is downloaded. Execute the ros-setup.sh file in the configuration folder. You may need to execute the execute permission first.

`cd <RedHerring-Download-Location>/RedHerring/configuration`

`chmod +x setup.sh`

`./setup.sh`

Enter your password if it asks and wait for everything to install.
#Setting up the IDE(QtCreator)
The IDE we use is called QtCreator. We have found that it integrates well with ROS and other applications (Qt) and is less of a hassle then Eclipse. Install it through apt-get **NOT** from their website, because apt-get will install a few other essential applications.

`sudo apt-get install -y qtcreator`

Open up the application through your terminal by typing `qtcreator`. Open an existing project by selecting
Open Existing Project. Navigate to the `RedHerring/ros` directory and selecting the `CMakeLists.txt` file. It will ask you for a build location, enter the location of the ros folder _<LOCATION>/RedHerring/ros/build_ where <LOCATION> is the location of the folder.


Now after the project has compiled, in the file explorer or another terminal head over to the RedHerring/ros directory and delete the build and devel folders if they are there.


`rm -rf build devel`

Back in QtCreator, under Project->Build Settings add the following to the cmake arguments

`-DCATKIN_DEVEL_PREFIX=../devel -DCMAKE_INSTALL_PREFIX=../install`


# Other Useful Applications
## OpenCV (Standalone)
## Gazebo
## Jenkins