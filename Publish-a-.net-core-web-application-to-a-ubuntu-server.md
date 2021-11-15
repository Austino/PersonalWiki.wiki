# Publish a .net core web application to a ubuntu server.

In this tutorial, we will cover the whole process of taking a .net core web application and publishing onto a Ubuntu server. 

For the purposes of this demostration we will use a .net core application developed on VS2019 and deploy to a Ubuntu webserver running appache. 

## 1. Create .conf file
<VirtualHost *:80>
   ServerName indranibridal.co.uk
   ServerAlias www.indranibridal.co.uk
   ProxyPreserveHost On
   ProxyPass / http://localhost:6000/
   ProxyPassReverse / http://localhost:6000/
   RewriteEngine on
   RewriteCond %{HTTP:UPGRADE} ^WebSocket$ [NC]
   RewriteCond %{HTTP:CONNECTION} Upgrade$ [NC]
   RewriteRule /(.*) ws://127.0.0.1:5000/$1 [P]
   ErrorLog ${APACHE_LOG_DIR}/error-webnix.com.log
   CustomLog ${APACHE_LOG_DIR}/access-webnix.com.log combined
RewriteCond %{SERVER_NAME} =indranibridal.co.uk [OR]
RewriteCond %{SERVER_NAME} =www.indranibridal.co.uk
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>