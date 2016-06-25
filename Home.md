# Server requirements:
* PHP 5 or higher
* MySQL 5.3 or higher

# Installation steps:

1. Execute MySQL database scripts.

	1.1. 	For english version execute /database/eng/structure/database.sql  
		For russian version execute /database/rus/structure/database.sql  

	1.2.	For english version execute all scripts from folder /database/eng/data  
		For russian version execute all scripts from folder /database/rus/data  

  _Database with name "ipcar" should be created_  


2. Update configuration in /sources/init.php file  

	2.1.  For english version:  
                 `$configuration->lang = "eng";`  
	      For russian version:  
                 `$configuration->lang = "rus";`  

	2.2. Update name and url of the website:  
	     `$configuration->wwwroot = 'http://www.siteroot.com';`  
	     `$configuration->siteName = 'siteroot.com';`  

	2.3. Update email addresses:  

	      `$configuration->supportEmail = 'support@siteroot.com';  
              $configuration->contactEmail = 'contact@siteroot.com';`  


	2.4. Configure connection to the database:  
  
	     `$db = array(  
	      "type" => 'mysql',  
	      "host" => 'localhost',  
	      "port" => "",  
	      "name" => 'dbname',  
	      "user" => 'dbuser',  
	      "pass" => 'dbpassword'  
	    );`  


# Access management console:

1.1. Go to _http://web_site_domain/management_

1.2. Login as administrator  

`Email: admin@admin.com  
Password: 1`  

