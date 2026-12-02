# Android Data Persistence Using SQLite
## 1. Introduction
SQLite is a compact database employed within Android apps to locally store information. With this database, users can save and extract data despite the closure of the application.
This article highlights the basics of SQLite and how they can be applied within the SmartTask Employee Task Management App.
## 2. What Is SQLite?
SQLite helps in organizing and managing the application data.
Terms:
* **Database:** Holds data.
* **Table:** Helps to organize data.
* **Row:** Individual record.
* **Column:** Type of information.

In Android SQLiteOpenHelper helps in creating and managing SQLite databases.
## 3. Basic Database Operations (CRUD)
CRUD involves four basic functions of database management:
* **Create:** Create a new task.
* **Read:** See saved tasks.
* **Update:** Modify the task information.
* **Delete:** Delete a task.

SmartTask enables the CRUD functions to handle employee task assignments and tracking.
## 4. Applying SQLite to SmartTask Example
Information that can be stored using SQLite includes:
* Names of employees and their departments.
* Descriptions of tasks and their deadlines.
* Priority of tasks.
* Status of task completion.
## 5. Wireframes and Application Design

It is essential that developers design wireframes prior to programming in order to visualize the appearance and functionality of the application.
Wireframes for SmartTask should include:
1. Login screen.
1. Dashboard.
1. Task management.
1. Communication.
1. Document storage.
1. Productivity analytics.

Wireframes will enable the determination of the data required on each screen. Such data can then be put into database tables.
## 6. Using Google Cloud Platform (GCP)
Google Cloud-based services will assist SQLite in offering online storage and sync.
These are:
* Firebase Authentication for user authentication.
* Cloud Firestore for sharing and syncing tasks.
* Firebase Cloud Messaging for notifications.
* Google Cloud Storage for files.

SQLite offers local storage, whereas cloud storage allows information to be shared amongst authorized users.
GCP eligible credit can support students to test out cloud services and implement their application functionality.
## 7. Conclusion
Database management is an essential component in the development of mobile applications that store data using Android. Knowledge about databases, CRUD, and wireframes will help to create a structured application.
For SmartTask, the SQLite database can handle all local task data while Google Cloud provides further services.
## 8. Resources
https://developer.android.com/training/data-storage/sqlite

https://developer.android.com/training/data-storage/room

https://firebase.google.com/docs

https://docs.cloud.google.com/docs