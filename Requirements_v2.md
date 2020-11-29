# 1. Introduction
## 1.1 Purpose of Document
This document describes the objective, functional requirements, and input file specifications for Release 2 of this project.

# 2. System Purpose

This web-based application aids the clients to generate a timetable for the courses offered and assist the client through this process by providing a user-friendly environment. The application gives an interface to upload all the data files required(data of the course instructors, basket-wise data of the courses and available classrooms and their respective accommodation capacities) to generate the timetable. The application processes these files and generates a primary time table taking care of all the needs and constraints.

## 2.1  Responsibilities
The primary responsibilities of the Assist tool:
* Provide a user-friendly environment to generate the time-table.
* Generate a reliable time-table with the provided information.
* Detect the clashes occurred when two courses are assigned the same slot.
* Detect the clashes when the same instructor is assigned courses in the same slot.

# 3. Functional Objective

* The application uses web-based frameworks like Django, etc. to interact with the user.
* The application provides an interface to upload the csv files containing data about courses, Baskets, Instructor and classroom.
* It handles all the clashes between slots.
 

# 4. Input File Specification

* course_basket_semester : A csv file containing the Course No., Semester, and what each course meant to each branch (Dept. Elective, Dept. core etc..) .
* Class_capacity : A csv file for the information about the class and its respective strength.
* course_faculty : A csv file that lists the course no. and its respective instructor.

# 5. Non-Functional Objective
### User-Friendly
Users of the time-table assist tool will be of all sorts and types and not all of them will be experienced with computers, so it 
should be as user friendly as possible.
### Correctness
The final time-table generated should be correct and should not print incorrect data in the timetable.
### Extensible
It should be enhanced with new features as per future requirements.

 