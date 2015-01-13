Welcome to the slingshot wiki!

Automated Linux Package Installer for CentOS 7

Slingshot is a script to automate the installation and configuration of Linux software packages. Slingshot has and uses a template/messaging system.

You can use Slingshot to create custom server setups by writing script modules. Script modules should start by copying and modifying the Slingshot script temple module.

The Slingshot base installs and configures the (Apache, MariaDB, PHP and NTP) packages and is a basic “LAMP” system.

Slingshot was designed to be extended easily by adding new module scripts. Module scripts are placed in the run queue to be executed a in specific order (LIFO). 

Slingshot allows you to add your own custom packages and/or configurations that modify the base system to suit your needs.

<div class="ss-settings title">Variables That Need Setting</div>
<ol class="ss-settings list">
   <li>TIME_ZONE - Timezone for the server.</li>
   <li>USER_ID - Default user ID.</li>
   <li>USER_PW - Default user password.</li>
   <li>USER_NAME - Default users full name.</li>
   <li>HOSTNAME - The target host name.</li>
   <li>DOMAIN - The host domain name.</li>
</ol>
<ol start="7" class="ss-settings list">
   <li>GW - Host gateway IP.</li>
   <li>NM - Host network mask.</li>
   <li>INET_IP - Host internet IP.</li>
   <li>LOCAL_IP - (Not needed if ftping files)</li>
   <li>NETWORKS - Host networks.</li>
   <li>SERVER_ADMIN_EMAIL - Admin email.</li>
</ol>

<div style="clear:both;float:none;" class="ss-settings title">Certificate Information Variables</div>
<ol class="ss-settings certificate list">
   <li><span>C</span><span> - </span><span>Country Name: The two-letter ISO abbreviation for your country.</span></li>
   <li><span>ST</span><span> - </span><span>State or Province Name: The state or province where your organization is located. Can not be abbreviated.</span></li>
   <li><span>L</span><span> - </span><span>City or Locality: The city where your organization is located.</span></li>
   <li><span>O</span><span> - </span><span>Organization Name: The exact legal name of your organization. Do not abbreviate.</span></li>
   <li><span>OU</span><span> - </span><span>Organizational Unit: Optional for additional organization information.</span></li>
   <li><span>CN</span><span> - </span><span>Common Name: Since this is your root certificate, call it something like, the host domain name.</span></li>
   <li><span>E</span><span> - </span><span>Email Address: The email address for the CA (who to contact).</span></li>
</ol>

<div style="clear:both;float:none;" class="ss-settings title">Name Server Variables</div>
<ol class="ss-settings nameserver list">
   <li><span>MS1_NAME</span><span> - </span><span>The DNS Mail server (MX) name.</span></li>
   <li><span>NS1_IP</span><span> - </span><span>The DNS server IP.</span></li>
   <li><span>NS1_NAME</span><span> - </span><span>The DNS server name. ie (ns1).</span></li>
   <li><span>NS1_DOMAIN</span><span> - </span><span>The DNS server domain. ie (example.com).</span></li>
   <li><span></span><span> - </span><span>Repeat, for the second and third DNS servers.</span></li>
</ol>
<div style="clear:both;float:none;" class="ss-settings title">WordPress Variables</div>
<ol class="ss-settings nameserver list">
   <li><span>WP_DB_PREFIX</span><span> - </span><span>Wordpress database prefix. ie (dc_ , for Dynamic Computers).</span></li>
   <li><span>DB_NAME</span><span> - </span><span>Wordpress database name. ie (your company name).</span></li>
   <li><span>WP_INSTALL_DIR</span><span> - </span><span>Path to the Wordpress install directory.</span></li>
   <li><span>DB_ADM</span><span> - </span><span>Database admin user ID.</span></li>
   <li><span>DB_ADM_PW</span><span> - </span><span>Admin database user password.</span></li>
   <li><span>DB_USR</span><span> - </span><span>Default User to add to the database.</span></li>
   <li><span>DB_USR_PW</span><span> - </span><span>Default user password.</span></li>
</ol>