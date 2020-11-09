## Purpose of Document
This is a Requirements Specification document for a new web-based time table assist tool. This document describes the objective, functional requirement, and input file specifications for this project. This is the release_1 requirement document for this Sofware.

## Requirement Specification

The Sofware provides a web-based system that supports the clients to generate a timetable for the courses offered and assist the client through this process by providing a user-friendly environment. There will be an interface to upload all the data files. The Software processes these files and generates a primary time table after taking care of the below responsibilities.



## Responsibilities
The primary resbonsibility of the Assist tool:
* Detect the clashes generated when two courses assigned same slot.
* Detect the clashes when the instructor is assigned courses in same slot.

## Input file Specification

* Course_list: A CSV file containing the Course_no.,Course_name, Credits, and Instructor for the course.
* Class_room_Data: A CSV file for the information about the Class_no.,Strength.
* Instructor_Data: A separate CSV file that lists the slots assigned to a particular instructor.
* Basket_Info: CSV file with Basket and Course information.