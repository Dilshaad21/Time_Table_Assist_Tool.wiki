# 1. Introduction
## 1.1 Purpose of Document
This is a requirements specification document for a new web-based time table assist tool. This document describes the objective, functional requirement, and input file specifications for this project. This is the release_1 requirement document for this Sofware.

# 2. System Purpose

The sofware provides a web-based system that supports the clients to generate a timetable for the courses offered and assist the client through this process by providing a user-friendly environment. The software should give an interface to upload all the data files required to develop the timetable. The Software processes these files and generates a primary time table after taking care of all the needs and responsibilities.

## 2.1  Responsibilities
The primary responsibility of the Assist tool:
* Provide a user-friendly environment.
* Generates a reliable time-table with the provided information.
* Detect the clashes generated when two courses assigned the same slot.
* Detect the clashes when the instructor is assigned courses in the same slot.

# 3. Functional Objective

* The Software should use some web-based frameworks like Django, NodeJs, etc. to interact with the user.
* The Software should provide an interface to upload the csv file of courses, Baskets, Instructor, etc.
* It should handle all the clashes between slots.
* It Should also provide an option to do changes in the timetable accordingly change the final Time-Table.
* It Should provide an option to print or store the final time-table into the disk. 

# 4. Input File Specification

* Course_list: A csv file containing the course_no.,course_name, credits, and instructor for the course.
* Class_room_Data: A csv file for the information about the class_no.,strength.
* Instructor_Data: A separate csv file that lists the slots assigned to a particular instructor.
* Basket_Info: csv file with basket and course information.

# 5. Non-Functional Objective
### User-Friendly
Users of the time-table assist tool will be of all sorts and types and not all of them will be experienced with computers, so it 
should be as user friendly as possible.
### Correctness
The final time-table generated should be correct and should not print incorrect data in the timetable.
### Extensible
It should be enhanced with new features as per future requirements.

 