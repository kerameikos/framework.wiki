Apache is not required for functionality, but is necessary to provide cleaner URIs by making http://kerameikos.org a proxy for http://kerameikos.org:8080/orbeon/kerameikos/

1. Install Apache web server `sudo apt-get install apache2`
2. Enable mod_proxy `sudo a2enmod proxy`
3. Edit the default site configuration `sudo vi /etc/apache2/sites-enabled/000-default.conf` and insert the following before the `</VirtualHost>`:

***
    ProxyPass / http://localhost:8080/orbeon/kerameikos/
    ProxyPassReverse / http://localhost:8080/orbeon/kerameikos/
    
    <Location />
        Order allow,deny
        Allow from all
    </Location>

Save and exit the file. Restart Apache with `sudo service apache2 restart` for the changes to take effect. You should be able to access the home page of the harvester application by going to http://kerameikos.org

**Note** The XForms web form pages (admin panel) do not function via Apache Proxypass, so you will have to access the administrative section through Orbeon directly at port 8080.