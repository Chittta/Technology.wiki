File:  .htaccess

RewriteEngine On

# Custom redirects FIRST
RewriteRule ^donatesuccess$ /donatesuccess.html [L,QSA]

RewriteRule ^donatefailure$ /donatefailure.html [L,QSA]

# Allow next.js static files to be served
RewriteCond %{REQUEST_FILENAME} -f [OR]

RewriteCond %{REQUEST_FILENAME} -d

RewriteRule ^ - [L]

# Redirect everything else to index.html
RewriteRule ^ index.html [L]
