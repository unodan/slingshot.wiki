Welcome to the slingshot wiki!

Automated Linux Package Installer for CentOS 7

Slingshot is a script to automate the installation and configuration of Linux software packages. Slingshot has and uses a template/messaging system.

You can use Slingshot to create custom server setups by writing script modules. Script modules should start by copying and modifying the Slingshot script temple module.

The Slingshot base installs and configures the (Apache, MariaDB, PHP and NTP) packages and is a basic “LAMP” system.

Slingshot was designed to be extended easily by adding new module scripts. Module scripts are placed in the run queue to be executed at specific time. 

Slingshot allows you to add your own custom packages and/or configurations that modify the base system to suit your needs.