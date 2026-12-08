Campus Lost-and-Found Tracker
Project Overview
The "Campus Lost-and-Found Tracker"is a Java-based desktop application designed to help users manage lost and found items within a campus. It provides a simple graphical user interface where users can add, search, view, update, and delete item records.

The system also allows users to upload photos of reported items to make identification easier.

Features

-Add Records– Add information about lost or found items, including the item name, description, location, date reported, person name, and status.
-Search Records– Find specific records using Linear Search.
-Show All Records– Display all saved item records in the table.
-Sort Records A-Z– Arrange item names alphabetically using Insertion Sort.
-Update Status– Change an item's status when necessary.
-Delete Records– Remove selected item records.
-Photo Upload– Upload and preview an image of an item.

Object-Oriented Programming Concepts

This project applies the following Java OOP concepts:

1.Encapsulation– Uses private fields and getter and setter methods to protect and manage item data.
2.Inheritance– The `LostItem` and `FoundItem` classes inherit common properties and methods from the `item` parent class.
3.Abstraction– The `item` class is an abstract class that contains abstract methods such as `getPersonName()` and `getItemType()`.
4.Polymorphism– The child classes override the abstract methods to provide their own implementations.

Data Structures and Algorithms

-Singly Linked List– Uses `Node` and `ItemLinkedList` to organize and store item records.
-Linear Search– Searches for records by checking the available item information.
-Insertion Sort– Sorts item names alphabetically from A to Z.

Technologies Used

- Java
- Java Swing
- Apache NetBeans IDE
- Maven
- Git and GitHub

Project Structure

text
CampusLostAndFound/
│
├── src/
│   └── main/
│       └── java/
│           └── campuslostandfound/
│               ├── CampusLostAndFound.java
│               ├── LostFoundFrame.java
│               ├── item.java
│               ├── LostItem.java
│               ├── FoundItem.java
│               ├── Node.java
│               └── ItemLinkedList.java
│
├── item_photos/
├── pom.xml
└── README.md


How to Run the System

1. Open Apache NetBeans IDE.
2. Open the project folder.
3. Wait for Maven to load the project dependencies.
4. Clean and Build the project.
5. Run the `CampusLostAndFound.java` main class.
6. The system's main window will appear.

Limitations

- Item records are stored in the application's linked list while the program is running.
- Records are not permanently saved after closing the application.
- Uploaded photos are stored in the project's `item_photos` folder.

Project Purpose

The main purpose of this project is to provide a simple way to organize and manage lost and found items on campus while applying Java programming concepts, data structures, and algorithms.

Developers

Developed as an academic programming project.
