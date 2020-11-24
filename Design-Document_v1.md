# 1. Introduction

## 1.1 Design Overview 
Time-Table-assist tool is a web based application designed using HTML, CSS and Django. It takes course-slot data and classroom-capacity data from csv files located in the local file system and generates time tables if no clash occurs.

## 1.2 Intended Audience 

This web-based application is been designed to facilitate college faculties in making time table automatically.

## 1.3 References
* https://www.writethedocs.org/guide/
* https://www.pluralsight.com/guides/working-tables-github-markdown
# 2. Detailed Design 

Time-Table-Assist tool aims at finding/resolving the clashes that may happen due to the following:
* Courses opted by same batch of students are put in same slot.
* Courses taught by a particular faculty are put in same slot.
* One classroom is assigned to two or more courses at a particular time.
* One slot is scheduled more than once in a day.


## 2.1 Architecture

### Components

* **Files input interface** : This interface is used to select the files for course-slots data and classroom-capacity data from the local file system.

***

![input_interface_r1](https://github.com/Dilshaad21/Time_Table_Assist_Tool/blob/master/Images/input_r1.jpg)

***


*  **Time table output interface** : This interface is used to show the time table generated to the user if no clash occurs.

***

![output_interface_r1](https://github.com/Dilshaad21/Time_Table_Assist_Tool/blob/master/Images/output_r1.jpg)

***


### Files 
course-slot data file and classroom-capacity data file

1. course-slot data file :
###
| S.no. | course | faculty | slot |
| -------------- | :--------- | ----------: | ----------: |

> * **course** contains the course code.
> * **faculty** contains the instructor code.
> * **slot** contains the slot.

2. classroom-capacity data file :
###
| S.no. | classroom | capacity |
| -------------- | :--------- | :--------- |

> * **classroom** contains the name of the classrooms.
> * **capacity** contain the number of students that can be accommodated.
  
## 2.2 Frameworks/Tools 

* Django is used for implementing the algorithm.
* HTML, CSS and JavaScript is used for designing input and output interface.  
