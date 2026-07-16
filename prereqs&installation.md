## Overview

1. Prepare the Windows Server OS by turning it into a web server
2. Install prerequisite programs (PHP, PHP Manager, URL Rewrite, VC++ Redistributable, MySQL, HeidiSQL)
3. Install osTicket and confirm it's running as a website on the server
4. Enable required PHP extensions and assign folder permissions osTicket needs
5. Finish the install wizard by registering the admin account and database
6. Confirm osTicket is reachable by both agents and end users
7. Clean up leftover setup files that pose a security risk

## 1. Prepare the Windows Server OS

Install and enable the web server (IIS) role through Server Manager, including the Application Development features and the IIS Management Console

1. Win + r
2. Type "optionalfeatures" and press enter

![Image](./Screenshots/1.png)

3. Find "internet information services" and check "web management tools"
4. In "internet information services" also check "world wide web services"
5. Press ok

![Image](./Screenshots/2.png)

6. Open browser and type "http://localhost" to confirm windows 10 machine is now acting as a web server

![Image](./Screenshots/3.png)

## 2. Install Prerequisite Programs

1. Install PHP Manager for IIS
2. Install the VC++ Redistributable
3. Install the URL Rewrite module
4. Install PHP:
   - Create a C:\PHP directory
   - Extract the PHP (Non Thread Safe) files into C:\PHP
   - Register PHP with IIS through PHP Manager
   - Restart IIS (stop and start the server) so the changes tales effect
5. Install MySQL:
   - Choose the Server-only or Standard setup type, then run the configuration wizard
   - Set a root password you'll reuse when configuring osTicket's database connection
6. Install HeidiSQL:
   - Open HeidiSQL and create a new session using the root credentials from the MySQL install
   - Connect to the session and create a new database named osTicket

## 3. Install osTicket as a Website

1. Download the latest osTicket release from the official GitHub Repository
2. Extract the archive and copy the "upload" folder into C:\inetpub\wwwroot
3. Rename the copied "upload" folder to "osTicket"
4. Restart IIS
5. Confirm it's reachable: in IIS Manager, go to sites -> Default Web Site -> osTicket -> Browse \*80

![Image](./Screenshots/4.png)

## 4. Enable Features and Assign Permissions

1. In PHP Manager, enable the extensions osTicket needs: php_imap.dll, and php_opache.dll
2. Rename "include\ost-sampleconfig.php" to "include\ost-config.php" inside the osTicket folder
3. Grant write permissions on ost-config.php: disable inheritance, remove all existing permissions, then add everyone with full control (temporary)

![Image](./Screenshots/5.png)

## 5. Complete the Install Wizard

1. In the browser, click continue on the osTicket installer
2. Enter a help desk name
3. Enter a default system email (this is what receives messages from end users)

![Image](./Screenshots/6.png)

4. Enter the MySQL database name: osTicket 5. Enter the MySQL username: root
5. Enter the MySQL password you set earler

![Image](./Screenshots/7.png)

7. Click "Install Now!" and confirm is completes without errors

![Image](./Screenshots/8.png)

## 6. Confirm osTicket can be reached by other users as well as staff

Staff URL: http://localhost/osTicket/scp

![Image](./Screenshots/9.png)

User URL: http://localhost/osTicket/

![Image](./Screenshots/10.png)

## 7 Remove any Security Risks

1. Delete the osTicket setup folder (osTicket won't let you proceed to configuration while it still exists)

![Image](./Screenshots/11.png)

2. Set the "include\ost-config.php" file back to Read-only permission
