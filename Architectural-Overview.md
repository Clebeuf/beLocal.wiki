## beLocal Server Stack

### Current Server Configuration

beLocal is currently running through AWS.  
NGINX is the web server of choice due to its versatility and freshness over Apache.  
Django REST API is used to interface with our MySQL database.
For serving Python (Django is written in Python) we utilize Gunicorn, recommended in the Django documentation.


The following diagram represents the current configuration of the modules installed in our AWS ec2 Ubuntu server.
![beLocal Server configuration](https://www.lucidchart.com/publicSegments/view/547261fe-b344-47c8-9f43-67ab0a00d74a/image.png)
