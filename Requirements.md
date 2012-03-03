# Requirements
ImproveMyCity is a Joomla! based component and its requirements are limited to:

* Joomla! 2.5.x running on web server (versions 1.6.x and 1.7.x are also compatible but v2.5.x is suggested for security reasons) 

* Access to Joomla Administrator Panel with appropriate rights on the Extension Manager

* ImproveMyCity creates 4 database tables that automatically dropped if component is uninstalled 

* It is suggested (but not required) to download map-icons for your categories (displayed on map) from [Nicolas Mollet map icons collection](http://mapicons.nicolasmollet.com)

## Requirements for Joomla 2.5.x, 1.7.x and 1.6.x

|**Software**|**Recommended**|**Minimum**|**More information**|
|:---------|:----------|:----------|:----------|
|PHP*|5.2 +|4.3.10|http://www.php.net|
|MySQL**|4.1.x +|3.23|http://www.mysql.com|
|Apache*** (with mod_mysql, mod_xml and mod_zlib)|2.x +|1.3|http://www.apache.org|
|Microsoft IIS****|7|6|http://www.iis.net|

*Do not use PHP 4.3.9, 4.4.2 or 5.0.4. These releases have known bugs that will interfere with installation. Zend Optimizer 2.5.10 for PHP 4.4.x also has serious bugs and you should ask your host to upgrade to a newer version. Joomla! versions 1.5.15 + are compatible with PHP 5.3. Note that the OpenID library is not yet compatible with PHP 5.3.

**Joomla is not yet compatible with MySQL 6.x.

***In order to use SEO URLs, you will need to have the Apache mod_rewrite extension installed.

****For Microsoft IIS (depending on your setup) you may need the following:

* PHP 5.2 - [Installation Instructions](http://www.php.net/manual/en/install.windows.php)
* MySQL 5.1 - [Installation instructions](http://dev.mysql.com/doc/refman/5.1/en/windows-installation.html)
* Microsoft URL Rewrite Module - Required for SEO URLs only 
* FastCGI - [Download for IIS6](http://www.iis.net/downloads/default.aspx?tabid=34&g=6&i=1521). [Download for IIS7](http://www.iis.net/downloads/default.aspx?tabid=34&i=1299&g=6)

**Joomla 1.6 will require PHP 5.2+ and MySQL 5.0.4+.**

*For more information visit [Joomla Technical Requirements page](http://www.joomla.org/technical-requirements.html)*
