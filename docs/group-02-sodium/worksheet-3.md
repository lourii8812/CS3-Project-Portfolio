# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Students | Represents the students whose attendance is being monitored.  | To store student information and record their attendance status. |
| Adviser | Represents the teacher in charge of the entire class.| To supervise and confirm the attendance records.  |
| Class_Monitor | Represents the student in charge of monitoring attendance. | To update and monitor attendance status of fellow classmates. |
| Attendance_Sheet | Represents the attendance record of the students for a specific time and subject period. | Keeps track of students who are present, tardy, or absent.  |
| Subject_Teacher  | Represents the teachers who handle other subjects.| They can monitor and and record the student's attendance status during their respective classes.|
| Admission_Slip  | Reperesents the slip issued by the students who are tardy of absent.|It is the document that accounts for the students who are late or absent.|
#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Inheritance `Class_Monitor —▷ Students` | Class_Monitor is a specialized type of Students that inherits basic student attributes and behaviors while adding duties for monitoring and updating class attendance. |
| Association `Class_Monitor 1 ─── * Attendance_Sheet` | A Class_Monitor interacts with Attendance_Sheet records to log and update students' attendance statuses during class periods. |
| Association `Subject_Teacher 1 ─── * Attendance_Sheet` | A Subject_Teacher reviews, records, or confirms the Attendance_Sheet for the specific subject and time period they teach. |
| Association `Adviser 1 ─── * Attendance_Sheet` | The Adviser oversees and checks Attendance_Sheet records to monitor overall class attendance and follow up on absences or tardiness. |
| Association `Students * ─── * Admission_Slip` | Students who are tardy or absent are linked to an Admission_Slip that accounts for their late arrival or absence. |
| Association `Adviser 1 ─── * Admission_Slip` | The Adviser reviews, validates, or issues Admission_Slip records for students returning after an absence or tardiness. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

In our proposed system, the classes work together to track daily attendance and manage student absences or tardiness. 
During each class, the Class_Monitor logs student statuses on the Attendance_Sheet, and the Subject_Teacher checks and confirms it for their subject period.
The Adviser reviews all Attendance_Sheet records across different subjects to monitor the whole class and spot absences or late arrivals.
Tardy or absent Students are linked to an Admission_Slip, which the Adviser checks, validates, or issues when they return to class. 
