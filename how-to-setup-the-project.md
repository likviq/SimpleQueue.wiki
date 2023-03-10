1) Завантажити mysql workbench за допомогою туторіалу:
https://dev.mysql.com/doc/workbench/en/wb-installing-windows.html#wb-windows-mi

2) Створіть нового користувача у workbench та видайте йому потрібні права(вкладка Administrative roles) - 
https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-navigator-management-users-and-privileges.html

![image](https://user-images.githubusercontent.com/80317021/168636413-86ca1cf8-72d2-4046-82d7-27e47beef2bb.png)

3) Створити secret.json:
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

4) Є два варіанти:
- Варіант 1: якщо є непорожня папка з міграціями, то:
Відкрити Package Manager (View - Other Windows - Package Manager Console)
В Default Project обрати SimpleQueue.Data
Написати Update-database та застосувати.
- Варіант 2(найкращий варіант, але так краще не робити):
Видалити папку з міграціями, та створити їх вручну(операції ті ж самі, що й у першому варіанті, але перед update-database потрібно ще створити міграцію за допомогою Add-migrations <Ваша назва>.

Переглядати базу даних можна через workbench, або консоль mysql.
Отримати доступ до сховища з картинками можна переглянути в застосунку Azure Storage Explorer.

