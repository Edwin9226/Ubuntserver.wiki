problem
    Not Found

    The requested URL /phpmyadmin/ was not found on this server.

    Apache/2.2.17 (Ubuntu) Server at localhost Port 80


Welcome to the Ubuntserver wiki!
sudo -H gedit /etc/apache2/apache2.conf

Then add the following line to the end of the file:

Include /etc/phpmyadmin/apache.conf

Then restart apache:

/etc/init.d/apache2 restart
