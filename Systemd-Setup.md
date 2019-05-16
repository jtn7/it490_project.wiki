## Setting up Systemd

* Place the service file in the /etc/systemd/system/ directory.

* use **sudo nano /etc/systemd/system/project_startup.service** to edit your file

* use **systemctl status project_startup.service** to check the status of your service. 

* On line 7, change it to match your project directory.

* On lines 10 and 13, change the path to match your docker-compose.yml file.

## Starting the service

* sudo systemctl enable project_startup.service

* sudo systemctl start project_startup.service

## Stopping the service

* sudo systemctl disable project_startup.service

* sudo systemctl stop project_startup.service