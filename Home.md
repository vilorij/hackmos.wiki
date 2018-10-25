## CloudGPU FAQ

***

### How to login into server with SSH
 
`ssh -a root@%ip_address%`
 
For example:
 
`ssh -a root@85.17.45.19`
 
### How to manage Docker
Note: all Docker commands must be executed from the ~/tensorflowdocker folder
 
# docker-compose exec tf bash — login into Docker container command line
# docker-compose logs — show Docker container logs
# docker-compose up -d — start the jupyter-notebook daemon
# docker-compose stop — stop the daemon
# docker-compose restart — restart the daemon
 
How to upload SSH file (s) directly to the docker via the terminal
Directly - no way. But there is a way: first upload files to the virtual machine. By volume directive in the file ~/tensorflowdocker/docker-compose.yml to connect the files to the container with Jupiter to an arbitrary folder.
 
Files in the docker can not be directly uploaded. It is possible to preliminarily upload them to the virtual and then connect them inside the container with Jupiter to an arbitrary folder, using the volume directive in the file ~/tensorflowdocker/docker-compose.yml
 
How to transfer files from VPS
First method: scp root@%vps_ip_address%:/path/to/file . - shall download /path/to/file into the current directory
Second method: install Midnight Commander file manager (mc) and login into VPS machine through the F9 menu -> Right -> Shell link… -> root@vps_id_address%->enter password. Right pane of mc should list the VPS filesystem; selected files & folders could be copied with F5. Press TAB to switch between panes.

 
How to manage Ubuntu packages in Docker
First login into Docker container:
# cd ~/tensorflowdocker
# docker-compose exec tf bash
Then from within the Docker container standard apt tools are available:
# apt-get update && apt-get install %packagename%
# apt-cache search %query%
 
How to list available GPUs and NVIDIA driver version
Use NVIDIA SMI command line utility:
 
# nvidia-smi
Mon Oct  8 10:16:43 2018       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 390.72                 Driver Version: 390.72             |
|-------------------------------+----------------------+----------------------+
 
 
How to do all of above from within the Jupyter Notebook

To open Jupyter built-in terminal, locate an item “Terminal” in the top right “New” drop-down menu:



To connect remote SSH servers from Jupyter Notebook Terminal, install and use ssh/scp tools:

apt install ssh
ssh root@%ip_address%
scp root@%vps_ip_address%:/path/to/file

NVIDIA CUDA Toolkit and utilities are available from the Terminal.
 
 
 
 
 
 
 
 
 
 
 
Instruction for Cloud Servers 
Follow the link: https://www.reg.ru/cloudvps/order_free?token=hackmoscow2018
It is enough of one account per command. After creating the server, the letter with a root-password will be sent to the specified e-mail.

Завершение регистрации в облачных серверах
 
 
After registration you will be taken to the servers management panel. Ignore the message «Your account is not protected enough». There is no need for this on Hackathon.

Панель управления серверами
 
 
On the «Service's Balance» tab make sure that the bonus balance is equal to 250 bonuses. If there are no bonuses, refer to REG.RU rack. 

Вкладка «Баланс услуги»
 
To create a server, push «Add server» button on «Servers» tab. There will be enough bonuses for three days of work of one Cloud-4 server or two Cloud-3 servers. 

Выбор параметров сервера
If you need more resources, then you should reconsider the idea of your project.You can use applications, but make sure that the set of incoming software suits you.
 
After creating the server, copy the password and save it. 
Процесс создания сервера
 
 
Click on the server name and go to the server management page. 
Страница управления сервером
 


