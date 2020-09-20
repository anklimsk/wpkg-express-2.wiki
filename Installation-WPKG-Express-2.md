## Installation WPKG Express 2

1. Install WPKG Express 2 using composer:
  `composer create-project anklimsk/wpkg-express-2 /var/www/wpkg`,
  where `/var/www/wpkg` is Document Root directory.
  Or just download the [latest release](https://github.com/anklimsk/wpkg-express-2/releases/latest)
  from [Releases](https://github.com/anklimsk/wpkg-express-2/releases) and extract
  the archive to the Document Root directory.
2. Set the [DocumentRoot directive](https://httpd.apache.org/docs/trunk/mod/core.html#documentroot)
  for the domain to [`DocumentRoot /var/www/wpkg/app/webroot`](https://book.cakephp.org/2/en/installation.html#production).
3. Make sure that an `.htaccess` [override is allowed](https://book.cakephp.org/2/en/installation/url-rewriting.html#apache-and-mod-rewrite-and-htaccess)
  and that `AllowOverride` is set to `All` for the correct DocumentRoot. For users having apache
  2.4 and above, you need to modify the configuration file for your `httpd.conf`
  or virtual host configuration to look like the following:
  ```apacheconf
  <Directory /var/www/wpkg>
       Options FollowSymLinks
       AllowOverride All
       Require all granted
  </Directory>
  ```
4. If you are using OPcache you should set the [opcache.blacklist_filename](https://www.php.net/manual/en/opcache.configuration.php#ini.opcache.blacklist-filename)
  configuration value with a file path to your blacklist (View cache):
  - For example, create a new file:
    `/etc/php/7.4/apache2/opcache-blacklist.txt`;
  - Specify the path for excluding files, e.g.: `/var/www/wpkg/app/tmp/cache/views/wpkg_*.php`;
  - Add the blacklist file path to your `php.ini` file:
    `opcache.blacklist_filename=/etc/php/7.4/apache2/opcache-blacklist.txt`;
  - Reload apache configuration: `sudo service apache2 reload`.
5. Navigate to the directory `app` application (`/var/www/wpkg/app`),
  and run the following command: `sudo ./Console/cake CakeInstaller`
  to start interactive shell of installer.
6. After the installation process is complete, in your browser go to the link
  `https://wpkg.fabrikam.com/settings` to change settings of application,
  where `https://wpkg.fabrikam.com` - base URL of installited WPKG Express 2.
7. Fill in the fields in the `Authentication` group settings (if required)
  and click the `Save` button.