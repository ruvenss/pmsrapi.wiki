# ⚠️ ATTENTION DO NOT USE THIS INSTALLATION FOR CONTAINERS OR PRODUCTION, THIS IS STRICTLY FOR THE DEVELOPERS ⚠️

I've create a bash script for easy installation on a Ubuntu/Debian 24 or greater Linux Distribution.

This wizard will guide you step by step in the most basic Developer setup, including adding the framework as a service, and checking if the min requirements are in your Linux Distro.

![](https://www.esa-automation.com/wp-content/uploads/2024/11/ARM-x86.jpg)
Currently the installation works on i86 and ARM instances. So this means that all required software exist and is compiled in those 2 architectures.

In order to deploy just copy and paste this instructions line by line in your bash console

1. `apt update`
2. `apt upgrade -y`
3. `apt install unzip`
4. `mkdir /home/my_microservice`
5. `cd /home/my_microservice`
6. `wget -q https://github.com/ruvenss/pmsrapi/archive/refs/tags/0.0.19.zip -O "pmsrapi.zip"`
7. `unzip -qq pmsrapi.zip && rm pmsrapi.zip`
8. `mv pmsrapi-0.0.19/* /home/my_microservice`
9. `./install.sh`

If everything has been done correctly, you should see the following the page after installing the microservice

![](https://github.com/ruvenss/pmsrapi/blob/main/documentation/pmsrapi_succesfull.jpg?raw=true)

This means that the micro service is now installed as a service in your server and it will automatically start even if you reboot the server.

This also means that the micro service will automatically update every time we push new code in the Main branch. if you would like to avoid this, just disable the cronjob that auto update the framework code in your crontab