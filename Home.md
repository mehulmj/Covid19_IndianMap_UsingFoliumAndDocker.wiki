Welcome to the Covid19_IndianMap_UsingFoliumAndDocker wiki!
---

WHAT IS DOCKER?
"A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. A Docker container image is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings."
To run any program we need an Operating System. Installing, booting and logging into an OS requires about half an hour. What if we need to run a program and delete the OS then again run the program and delete the OS and repeat the process. A Docker Container can do this task in a few seconds.
There are three ways of running an OS on a machine.
Bare Metal: Installing OS directly on the hardware.
Virtualisation: Using a hypervisor (like oracle virtual box) and running the image of the OS over it.
Cloud: Running the OS in the cloud instead of the hard drive.
Docker: Running OS in the Container using the Docker Container Engine.


ABOUT THE PROJECT
The project is based on a dynamic Indian map which displays the current covid19 situation in India using the various packages in python like folium,vincent,pandas and various other packages in python.The map shows the current covid19 cases in india and is made interactive for the user.
The website runs inside a container. The container is running on Redhat 8 Operating System. Various Docker concepts will be covered in this project, like Networking, Storage, Creating an image of a Container, Network alias, Setting up Server, YAML and much more.
SETTING UP THE PREREQUISITES
YUM
YUM in RHEL8 is a package managing tool which is used to install, remove, update or search a software.
Step 1: From the root user go to the location /etc/yum.repos.d/
Step 2: Create a repo of any name except those which already exists in the folder. Check by using ls command (new.repo).
Step 3: Type the code given in fig 1 in the repo file and save it.
Step 4: Check if yum is configured but using the command yum repolist
Step 5: Install Python3.
DOCKER
Installing Docker over the base OS RHEL 8.
Step 1: Install Docker using yum command:- yum install docker-ce --nobest
Step 2: Check Docker version after installation:- docker version
Step 3: Configure the Docker repository in the location /etc/yum.repos.d/ of base OS RHEL 8 by creating a repo named docker.repo, write the code given in fig 3 and save the file.
Step 4: Start the Docker:- systemctl start docker
Step 5: Get an image of Centos:latest from Docker Hub Public Repository:- docker pull centos:latest.
fig 3fig 4APACHE WEB SERVER
Install Apache :- yum install httpd
Start the web server :- systemctl start httpd
CREATING VOLUME FOR PERSISTENT STORAGE
There are two types of storage ephemeral and persistent. Ephemeral storage is temporary whereas persistent storage is permanent. Here, by saying that ephemeral storage is temporary means that the data stored in this storage exists as long as there is no corruption in the OS.
When a server(Container) fails then another server runs within a second but all the data stored in the previous server gets destroyed, as data stored in Docker in ephemeral. Hence there is a need to create persistent storage which can be shared by various containers. This way changes made on the data by any of the servers are visible from the other servers and also a failure of any server will not affect the data. This is because the storage/volume takes the space from local drive i.e. RHEL8 (base OS of the Docker).
Create a volume:- docker volume create storage1
Binding of the storage to a file will be done while launching the Container.
BUILDING UP A LOCAL AREA NETWORK
Docker creates isolation of networks i.e. two containers in different networks can not communicate/ping each other. This network isolation provides safety and also the data traffic of the Containers gets distributed. If in a network we have various Containers then for the containers to ping each other we have to create a link between them. This link will be created while launching the Container. 
LAUNCHING THE SERVER CONTAINER

Option -it means the Container will open in interactive mode and a terminal will launch.
Name of the Container is given using the name option.
All the webpages in Apache Webserver are saved in the folder /var/www/html. At the time of server failure, we do not want to lose these data and also any changes made in the data by a server should be reflected in all other servers. Hence we will mount the storage/volume at this location.
For yum to work inside the container, the most reliable method is to get a copy of local yum set up inside the Container. This is done by getting all the data of /run/media/root/RHEL-8–0–0-BaseOS-x86_64 and keep a copy in the Container using -v.
Sometimes when we ping a site multiple times we get a different IP address. This might happen because they have various servers(Containers) having a common name but different IP addresses. This common name is called alias name. The alias name is created using the command - network-alias.
LINK, PORT
Finally, the network name and the OS image to be taken for launching the Container is given. Now we are inside the Container.
The copy of local yum data is stored in this Container, so all we have to do is create a repo pointing to that location where this copy is saved. Before that, we have to remove all the existing repos from the Container(fig 6).
Now create a repo with any name(new.repo) and write the below code as shown in fig 7.
BUILDING WEBSITE IN THE SERVER CONTAINER
Given below is the python code which is generating a map using folium and marking all the states using the coordinates stored in a CSV file. These markers show the count of current corona positive cases in each state and detail information about it. These data are being extracted from the MOHFW site.
Running Shell command inside PHP to run Python (fig 9).
To run this python code installation of few modules is required. 
Installation of Apache Web server inside the Container using yum:- yum install httpd
Outside the Container starting the server and keeping it on even after multiple restarts of the OS is simple.
To start the server:- systemctl start httpd
To keep the server on even after restart:- systemctl enable httpd
But inside the Container systemctl does not work. Systemctl is a process which communicates over systemd. Systemd is a process which runs while booting the OS(like init in ubuntu). On launching a Container booting never happens thus, systemd never runs. Hence, systemctl does not work inside the Container.
Each time we start a Container .bashrc runs. So, adding a few lines of command will make the server to run even after multiple restarts. Location of the file is /root/.bashrc. Make the changes as shown in the fig 8.
RUNNING THE WEBSITE 
RUNNING WEBSITE FROM THE BASE OS (RHEL8)
SETTING UP SERVER TO BE ACCESSIBLE BY THE CLIENT IN EXTERNAL NETWORK (like windows)


RUNNING THE WEBSITE IN WINDOWS
CREATING MULTIPLE SERVERS
Having only one server is not preferable. As the number of clients increases the load on the server increases resulting in it's slowing down. If there is only one server then crashing down of that server will not be acceptable. Hence there is a need to have multiple servers. All these servers will share the storage/ volume. The traffic of one server will not go to another. Thus the load will be balanced.
To have multiple servers more containers are supposed to be created such that all are a clone of each other (except the IP). Creating a huge number of containers manually is time-consuming and is not the most accurate way. There are two ways to create such a huge number of containers. 
I. CREATING IMAGE OF THE CONTAINER & UPLOADING IT IN THE DOCKER HUB PUBLIC REPOSITORY
 YAML CODE TO AUTO CREATE DOCKER CONTAINER 
"Infrastructure as code is the process of managing and provisioning computer data centers through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools."
It is difficult to create containers on large scale manually. Hence Infrastructure as code can be used to create machine understandable code to make this process automated. One type of Infrastructure as code is YAML (Yet Another Markup Language).
For using YAML in Dockers we need to download Docker Compose and start it.
curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname-S)-$(uname-m)"-o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
#mkdir /mycompose
cd /mycompose
Write the YAML code
vi docker-compose.yml
Run the YAML code 
docker-compose up -d
