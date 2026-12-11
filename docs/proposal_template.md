# 📌 Project Proposal (Draft)

## 📝 Project Title  
*ATTENDIFY: An attendance software*  

---

## 🔍 Problem Statement  
Teachers and school staff often have a hard time quickly understanding student attendance patterns. Looking at attendance records one by one takes a lot of time, especially when there are many students.
This project will solve that problem by creating a simple program that reads attendance data from a JSON file and shows clear, useful information, such as people who are often late, who has many absences, and overall class attendance summary.  
(Program will use attendance.json

---

## 🎯 Project Objectives    
- Objective 1: To load and read student attendance data from a JSON file.
- Objective 2: To help users easily see important attendance information (lates, absences, cutting classes, etc.).
- Objective 3: To practice using Python, JSON handling, lists, dictionaries, and menus.  

---

## ⚙️ Planned Features  
Your program must have **at least 5 features (minimum)**.  
We have provided **2 starter ideas** for each dataset — you must design **at least 3 additional features**.  

- Feature 1: *Student Identifier - Identifies students by their ID number.*  
- Feature 2: *Categorizer - Categorizes the type of offense.*  
- Feature 3: *Attendance Tracker - Stores the attendance data/status*  
- Feature 4: *Reasoning - Gives students the opportunity to explain why the offense happened.*  
- Feature 5: *Count Lates / Absent – Show how many times each student was late / absent.*  


---

## ⌨️ Planned Inputs and Outputs  

- **Inputs**  
  - User chooses a number from the menu
  - Student ID
  - Date
  - Reason of offence (if made one)

- **Outputs**  
  - List of all students
  - Attendance history of a specific student
  - Number of absences / lates per student
  - Attendance records for a chosen date

---

## 🧠 Logic Plan  
Describe your program’s logic:  

### Pseudocode  
1. Load the attendance.json file
2. Show a menu with options:
   1 - View One Student's Attendance
   2 - Count Absences
   3 - Display Reason (Absence)
   4 - Count Lates
   5 - Display Reason (Late)
   0 - Exit
4. Get the user's choice
5. Perform the chosen action
6. Repeat until the user chooses Exit


### Flowchart  
[Start]
    ↓
[Load attendance.json]
    ↓
[Show Menu]
    ↓
[Get User Choice]
    ↓
{Is choice 0?}
   Yes → [End]
   No  → [Run selected feature]
                   ↓
             [Show Result]
                   ↓
             [Back to Menu]

## 📂 GitHub Repository Link  
Paste your GitHub repository link here:  
`https://github.com/aldreijamirgarcia-commits/Bodestyne_Garcia_Singson_ComputerScience2`  

---
