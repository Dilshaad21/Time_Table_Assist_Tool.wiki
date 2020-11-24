# 1. Introduction

## 1.1 Design Overview 
Time-Table-assist tool is a web based application designed using HTML, CSS, JavaScript and Django. It takes three types of data viz the data of the course-instructors, the data of available classrooms and their respective seating capacities and basket wise data of each course from csv files located in the local file system and generates the time-table if no clash occurs or else shows the corresponding error.

## 1.2 Intended Audience 

This web-based application has been designed to aid the university and college faculties to automate the otherwise time consuming and cumbersome process of making time-table by just providing the available classrooms and their seating capacities' data, data of the course instructors and the data of basket-wise courses. 

## 1.3 References
* https://www.writethedocs.org/guide/
* https://www.pluralsight.com/guides/working-tables-github-markdown
# 2. Detailed Design 

Time-Table-Assist tool aims at finding/resolving the clashes that may happen due to the following:
* Discipline-Elective or Discipline-core course opted by same batch of students are put in same slot.
* Two or more courses taught by a faculty are given the same slot.
* One classroom is allocated to different courses at a time.
* One slot is scheduled more than once in a day.

## 2.1 Architecture

### Components
* **Files input interface** : This interface allows the user to select the files for course-instructors data, basket-wise data of courses and classroom-capacities data from the local file system.

***
![input_interface]( https://github.com/Dilshaad21/Time_Table_Assist_Tool/blob/master/Images/input_interface.png)

***


* **Time table output interface** : This interface shows the generated time-table and the slot wise courses data to the user.

***

![output_interface](https://github.com/Dilshaad21/Time_Table_Assist_Tool/blob/master/Images/output.png)


***

### Files 
* course-instructor data file
* classroom-capacity data file
* basket wise courses data file

1. course-instructor data file :
###
| S.no. | Course No. | Instructor | Strength |
| -------------- | :--------- | ----------: | ----------: |

> * **course No.** contains the course code.
> * **Instructor** contains the instructor code.

2. classroom-capacity data file :
###
| S.no. | Class | Capacity |
| -------------- | :--------- | :--------- |

> * **class** contains the name of the classrooms.
> * **capacity** contain the number of students that can be accommodated.

3. basket wise courses data file : 
###
| S.no. | Course No. | Semester | For CSE | For EE | For ME | For CE |
| -------------- | :--------- | -------------- | :--------- | -------------- | :--------- | -------------- |

> * **Course No.** is the code of the course.
> * **Semester** is the semester in which that course is being offered.
> * **For CSE** represents what this course is for CSE (Whether Discipline core / Discipline Elective / Elective)
> * **For EE** represents what this course is for EE (Whether Discipline core / Discipline Elective / Elective)
> * **For ME** represents what this course is for ME (Whether Discipline core / Discipline Elective / Elective)
> * **For CE** represents what this course is for CE (Whether Discipline core / Discipline Elective / Elective)
  
## 2.2 Algorithm
Our algorithm is using backtracking and recursion. The algorithm is similar to algorithm used in solving Sudoku.
First it checks if the the course can be allotted to first slot, if it is not possible to allot it to this slot then it goes over to the next  slot and checks if this slot can be given to the course, this process keeps going. If the course cannot be allotted to any slot, then we backtracks. After this the algorithm allots classrooms to courses.  

## 2.3 Frameworks/Tools used
* Django is used for implementing the algorithm at the back-end.
* HTML, CSS and JavaScript is used for making input and output interfaces.