# Instructions

## MongoDB Setup
You need to install MongoDB on your local to and create a project in atlas to be able to use the application.

### Local
Install MongoDB using the official docs for your system and make sure you can connect to it and created documents.

### Atlas
**Creating a Project**
1. Log in to MongoDB Atlas [cloud.mongodb.com](https://cloud.mongodb.com/) and go to the Projects page.
2. Click on the **New Project** button
![image](https://github.com/AshishS-1123/ClickUp-Clone/assets/64722310/ac9644ef-01ee-4e7e-83e0-9ba01ce8c787)
3. Enter a Project Name (*clickup-clone*) and click Next. In the next screen, you can add other people if you want and then click Create Project.

**Creating Database**
1. On the overview page, click on the Create deployment button as highlighted in the image below
![image](https://github.com/AshishS-1123/ClickUp-Clone/assets/64722310/9a259c97-f238-4ee1-816f-dac3f1d4f231)
2. The next screen will ask you to select select some configuration for your cluster.
Choose the **M0 Free** option, any provider and give your cluster a suitable name. Then click Create
3. Now you are redirected to the **Security Quickstart** page.
4. Choose the Authentication method as **Username and Password**, and note down the username and password you chose.
5. For the question **Where would you like to connect from, choose **My Local Environment** and add your current IP address
You can always update these settings from the **Security/Network Access** page.
![image](https://github.com/AshishS-1123/ClickUp-Clone/assets/64722310/0cf21e6c-9d5e-4a20-a2ec-dbc3de474e26)
6. Finally click on **Finish and Close**

**Adding DB URI to local config**
Once you are done with the above steps, you will be taken back to the **Project Overview** page, and it will contain the new DB cluster you just created.
![image](https://github.com/AshishS-1123/ClickUp-Clone/assets/64722310/8acfaa60-6263-4624-9a25-282ae6473dd6)

1. Click on the **Connect** button.
2. In the popup that opens, click on **Drivers** as we will be connecting to the DB using Nodejs
![image](https://github.com/AshishS-1123/ClickUp-Clone/assets/64722310/e8caad56-3217-4733-9051-5d3fd3330b43)
3. Choose the driver (Nodejs) and version (5.5 or later)
4. The popup will contain a connection string that looks something like 
```
mongodb+srv://{your_username}:<password>@{your_cluster_name}.tvufl1k.mongodb.net/?retryWrites=true&w=majority
```
Copy this string and replace the *<password>* part with the password you created.

5. Open the code repository that you cloned, go to the server folder and create a new file **config.env** at **server/src/config.env**
6. Copy the contents of **.env.example** into this file.
7. For the variable MONGO_URI, assign the connection string with your password that you copied.
Finally, your .env file should look something like
```bash
PORT=5000

MONGO_URI=<YOUR URL HERE>
MONGO_URI_TEST=mongodb://127.0.0.1:27017/test_clickup_db

JWT_SECRET=AytvcUZfnJhaigKKJkjgkjGKJGkj
JWT_EXPIRE=60min

EMAIL_SERVICE=
EMAIL_USERNAME=
EMAIL_PASSWORD=
EMAIL_FROM=

```
8. Install all dependencies using **yarn install** and start the server **yarn dev**
9. If all steps were done properly, you should see something like the following in the terminal output

![image](https://github.com/AshishS-1123/ClickUp-Clone/assets/64722310/7ca264a7-2dad-49bc-8ced-7d27ae946e3f)


**If you get some error regarding IP address not whitelisted, go to the **Security/Network Access** page, click on edit on one of existing IP address and select allow all**

Now, install the dependencies in client folder and start up that server too.



