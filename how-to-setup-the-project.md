1) Download mysql workbench with the help of the tutorial:
https://dev.mysql.com/doc/workbench/en/wb-installing-windows.html#wb-windows-mi

2) Create a new user in the workbench and give him the necessary rights (Administrative roles tab) - 
https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-navigator-management-users-and-privileges.html

![image](https://user-images.githubusercontent.com/80317021/168636413-86ca1cf8-72d2-4046-82d7-27e47beef2bb.png)

3) Create secret.json:
```json
{
  "ConnectionStrings": {
    "mySqlConnection": "server=localhost;database=SimpleQueueDB;user=root;password=your_password",
    "mySqlConfigConnection": "server=localhost;database=SimpleQueueDBConfig;user=root;password=your_password",
    "mySqlHangfireDbConnection": "server=localhost;database=HangfireDB;user=root;password=your_password"
  },
  "GoogleSecrets": {
    "ClientId": "1070453281257-ad8p7qpg890aqk9ngbl98qpte*######*.apps.googleusercontent.com",
    "ClientSecret": "GOCSPX-i6nQpNycV2wXQ2auiPx#######wEp"
  },
  "FacebookSecrets": {
    "AppId": "541927581#####1",
    "AppSecret": "6f5406d63d0f008af028b########a2c"
  },
  "IdentityClientSecrets": {
    "client_id": "#######",
    "client_id_mvc": "#######"
  },
  "ApiResoursesSecret": {
    "webapi": "##############"
  },
  "AzureStorage": {
    "blobStorage": "DefaultEndpointsProtocol=https;AccountName=simplequeuestorage;AccountKey=VgTukN7/m1LJnR3cgSJlaoiG5XEGZE8EET71WkbE9N37EzR############################IyENQw==;EndpointSuffix=core.windows.net",
    "blobContainerName": "image-container"
  }
}
```
4) There are two options:
- Option 1: if there is a non-empty folder with migrations, then:
Open Package Manager (View - Other Windows - Package Manager Console)
In the Default Project, select SimpleQueue.Data
Write Update-database and apply.
- Option 2 (the best option, but it is better not to do so):
Delete the folder with migrations and create them manually (the operations are the same as in the first option, but before update-database you need to create a migration using Add-migrations <Your name>.

You can view the database through the workbench or mysql console.
You can access the storage with images in the Azure Storage Explorer application.

If you are interested in, you can create a database schema:

![database2 0](https://user-images.githubusercontent.com/80317021/224407309-6e26cce1-a821-4564-8a35-60cd375fc061.png)
