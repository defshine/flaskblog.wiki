Introduce how deploy this project on Ubuntu.
====  
##Attention  
In this paper, I deploy this project in my work directory(/home/xin/workspace/python/flaskblog).  
You can chose another directory,so you should edit all the config file for the change.     
##Env  
1. System:Ubuntu 14.04  
2. Web Server: Nginx  
3. WSGI Server: Gunicorn  
4. Database: MySQL  
5. Monitor: Supervisor
  
  
##Install  
###Install software      
```  
$ sudo apt-get install python-pip  
$ sudo apt-get install mysql-server  
$ sudo apt-get install python-mysqldb  
$ sudo apt-get install nginx  
$ sudo apt-get install gunicorn  
$ sudo apt-get install supervisor  
```  
Above software or python package,please use apt to install,don't user pip  
###Download project and install  
Clone the code and setup   
```bash  
$ git clone https://github.com/defshine/flaskblog.git  
$ cd flaskblog  
$ pip install -r requirements.txt     
```  
###Database  
Create schema named flaskblog in MySQL,edit the username and password in config.py  
In flaskblog directory,run   
```bash   
$ python manage.py create_db  
$ python manage.py create_user -u admin -p 123456  
```   
###Setup server and add monitor   
Pay attention to all the port setting in each step 
```bash  
$ sudo cp flaskblog.conf /etc/supervisor/conf.d/
```  
Copy supervisor config file:  
```bash
$ sudo cp flaskblog.conf /etc/supervisor/conf.d/ 
``` 
Restart supervisor and start flaskblog:  
```bash  
$ sudo supervisorctl reload  
$ sudo supervisorctl start flaskblog  
```  
Look status:   
```bash
$ sudo supervisorctl status  
```  
##Nginx   
###Config and restart  
```  
$ sudo cp flask /etc/nginx/site-available/  
$ cd ../site-enabled  
$ sudo ln -s /etc/nginx/site-avalaible/flaskblog .  
$ sudo service nginx reload  
$ sudo service nginx restart  
```  
Look nginx status  
```bash    
$ sudo service nginx status  
```  
Visit:    
Access on http://127.0.0.1    
Admin on http://127.0.0.1/admin  

#Enjoy it!
 