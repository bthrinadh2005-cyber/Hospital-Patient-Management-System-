# Hospital-Patient-Management-System-
A menu-driven Hospital Patient Management System developed using C programming, implementing Linked List, Queue, and Stack for patient record management, consultation waiting lists, and history tracking.

## 1. Block Diagram
<img width="1536" height="1024" alt="2e9a7641104b1ee2160300265a0f34f8aecb9d7b222259be42780064ec9c4d84" src="https://github.com/user-attachments/assets/88888448-f9d6-49a8-b170-85206af23959" />



## 2. Project Overview

The **Hospital Patient Management System** is a menu-driven software application developed using the C programming language to manage basic hospital patient records and consultation activities efficiently. The system is designed using fundamental data structures such as Linked List, Queue, and Stack to organize patient information, manage waiting lists, and maintain consultation history.

The Linked List is used for storing and managing patient records dynamically, the Queue handles patients waiting for consultation based on the First In First Out (FIFO) principle, and the Stack maintains recently consulted patient details using the Last In First Out (LIFO) principle.

This project demonstrates the practical implementation of data structures, pointers, structures, dynamic memory allocation, and modular programming in C.

## 3. Objectives

- To develop a simple and efficient patient record management system.
- To store and manage patient details dynamically.
- To implement a waiting list using the Queue data structure.
- To maintain consultation history using the Stack data structure.
- To provide patient registration, searching, displaying, and deletion operations.
- To understand the practical applications of data structures in real-world systems.

## 4. Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | C |
| Data Structures | Linked List, Queue, Stack |
| Compiler | GCC |
| Memory Management | Dynamic Memory Allocation |
| Development Environment | Visual Studio Code / Code::Blocks |

## 5. System Architecture

The system is organized into different modules, with each module performing a specific patient management operation.

**Main Modules:**

1. **Patient Registration Module:** Accepts and stores patient details such as Patient ID, Name, Age, and Disease.
2. **Patient Record Management Module:** Displays, searches, and deletes registered patient records using a Linked List.
3. **Waiting Queue Module:** Manages patients waiting for consultation using the FIFO approach.
4. **Consultation History Module:** Maintains recently consulted patient details using a Stack.
5. **System Analytics Module:** Displays basic information such as total registered patients and patients waiting for consultation.

## 6. Data Structures Implementation

### Linked List

A Singly Linked List is used to store patient records dynamically. Each node contains patient information and a pointer to the next node. It supports insertion, traversal, searching, and deletion operations.

### Queue

A Queue is implemented to manage the patient consultation waiting list. It follows the FIFO (First In First Out) principle, where the patient who enters first is processed first.

### Stack

A Stack is implemented to maintain the consultation history. It follows the LIFO (Last In First Out) principle, allowing the most recently consulted patient to be viewed first.

## 7. Working Principle

When the program starts, the main menu is displayed to the user, providing different options for managing hospital patient information. When a new patient is registered, the system collects the patient's ID, name, age, and disease details and stores them in a dynamically allocated Linked List node.

The registered patient records can be displayed, searched, and deleted whenever required. When a patient is added for consultation, the patient's details are placed in the waiting Queue. The Queue follows the FIFO principle, ensuring that patients are processed in the order in which they are added. After consultation, the patient's details are pushed into the Stack to maintain consultation history. The Stack follows the LIFO principle, allowing the latest consultation record to be accessed first.

The system also provides basic analytics to display the total number of registered patients and patients currently waiting for consultation. All these operations are controlled through a menu-driven interface.

## 8. Functionalities

- Patient Registration
- Display All Patient Records
- Search Patient by ID
- Add Patient to Waiting Queue
- Process Patient from Waiting Queue
- Maintain Consultation History
- View Recently Consulted Patient
- Delete Patient Record
- Display System Analytics
- Exit the Application

## 9. Advantages

- Simple and user-friendly menu-driven interface.
- Efficient management of patient records.
- Dynamic memory allocation for patient information.
- Organized consultation waiting list.
- Easy access to recent consultation history.
- Practical implementation of fundamental data structures.

## 10. Future Enhancements

- Implement file handling for permanent patient record storage.
- Add user authentication for secure access.
- Develop a graphical user interface.
- Add appointment scheduling functionality.
- Integrate database support for large-scale record management.

## 11. Conclusion

The Hospital Patient Management System demonstrates the implementation of fundamental data structures using C programming. By combining Linked List, Queue, and Stack, the application provides an organized approach to patient record management, consultation waiting lists, and consultation history. This project helps in understanding pointers, structures, dynamic memory allocation, and the practical application of data structures in software development.

## 12. Author

**B.Thrinadh**

**Project:** Hospital Patient Management System  
**Domain:** C Programming and Data Structures  
**Language:** C
