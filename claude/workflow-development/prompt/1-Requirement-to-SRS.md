# Summary 

amar target hocche, ami jei requirement dei na keno,  @docs/Example-SRS.pdf ei rokom akta SRS banate hobe

ei example-srs file a jei pattern a, jei phase / section gulo maintain kore kora hoyeche, sei gulo section 

jeno must thake.


- IEEE-style structure follow korte paro. or suggestion nite paro.
- kivabe pdf make kora jai. using ai, kivabe IEEE standard srs create kora jai.

---

## make srs using claude prompt


### Requirements 

- below section prompt to put down in claude terminal

HRMS Application

One login panel for employee / user

Navigation:
Dashboard
Attendance(Today's Attendance, All Attendances, Reconciliations, Attendance Report)
Leave management(leave request, leave approve, leave report)

MVP:
- Dashboard
- Attendance(Today's Attendance, All Attendances)
- Leave management(leave request)

Full version
- Attendance(Reconciliations, Attendance Report)
- Leave management(leave approve, leave report)



Description MVP:
Dashboard page - need card for missed attendance, pending leave, pending wfh request, holidays, and other things
Now sign in from application.
List should be - start time, end time, duration, remarks

Full version:
Need attendance record from `zkt` machine and others.
Need approval flow for leave ,
The admin panel will configure the employee workflow, and approval requests will be sent to the designated approvers according to that workflow.

Role:
Employee
Flow approval employee
HR
Super admin

Tech:
Backend:  NestJS + Prisma
Frontend: Next + TypeScript
Database: PostgreSQL
UI:       Tailwind CSS
Infrastructure:  Docker


---

## Result / Output

i will get one html file. 

then sei file browser a open korte hobe, print mode a open kore pdf korte hobe.