## Exercise 1

=> (a) the returns are 3, 5 and 7 cuz they are the dashed arrows
=> (b) Course must have removeStudent(student) (message 2) and getCredits() (message 4), and UndergraduateStudent must have removeCredits(credits) (message 6)
=> (c) the credits still get removed even if the student was never enrolled, cuz messages 4 5 6 happen anyway. i would add an `opt` with the guard "student was enrolled" and put 4, 5 and 6 inside. message 7 stays outside

///////////////////////////////////////////////////

## Exercise 2

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant P as printer: Printer
    create participant E as enrollment: Enrollment
    S->>E: new Enrollment(student, course)
    S-)P: printConfirmation(enrollment)
```

=> (a) because enrollment doesnt exist at the start, it is created by the `new` message so its box starts lower. printer already existed so its in the top
=> (b) message 2 is asynchronous so its a solid line with an open arrowhead (not filled), cuz the service doesnt wait for the printout

///////////////////////////////////////////////////

## Exercise 3

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant C as course: Course
    participant L as lab: LabSession
    S->>C: hasLab()
    C-->>S: lab?
    opt course has a lab
        S->>L: reserveBench(student)
    end
```

///////////////////////////////////////////////////

## Exercise 4

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant W as waitlist: Waitlist
    User->>S: enroll(student, course)
    S->>C: hasSeatLeft()
    C-->>S: seat left?
    alt a seat is left
        S->>C: addStudent(student)
        S-->>User: "enrolled"
    else no seat left
        S->>W: add(student)
        S-->>User: "waitlisted"
    end
```

///////////////////////////////////////////////////

## Exercise 5

```mermaid
sequenceDiagram
    participant T as transcript: Transcript
    participant E as enrollment: Enrollment
    loop for each enrollment of the student
        T->>E: getGrade()
        E-->>T: grade
        T->>E: getCredits()
        E-->>T: credits
    end
```

///////////////////////////////////////////////////

## Exercise 6

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant St as student: UndergraduateStudent
    User->>S: enroll(student, course)
    S->>C: getPrerequisite()
    C-->>S: prereq
    S->>St: hasPassed(prereq)
    St-->>S: passed?
    break student has not passed the prerequisite
        S-->>User: "missing prerequisite"
    end
    S->>C: isOpen()
    C-->>S: open?
```

///////////////////////////////////////////////////

## Exercise 7

```mermaid
sequenceDiagram
    participant G as grades: GradeService
    participant St as student: Student
    participant A as advisor: Advisor
    par notify the student
        G-)St: notify(grade)
    and notify the advisor
        G-)A: notify(grade)
    end
```

///////////////////////////////////////////////////

## Exercise 8

|Sentence from the requirements|Fragment|
|---|---|
|"For each course in the student's list, …"|loop|
|"If the student asked for a printed timetable, also print it."|opt|
|"The student pays the fees either by card or by bank transfer."|alt|
|"If registration is closed, refuse and stop."|break|
|"Email the student and the advisor at the same time."|par|

///////////////////////////////////////////////////

## Exercise 9

```mermaid
sequenceDiagram
    actor Registrar
    participant S as service: WaitlistService
    participant C as course: Course
    participant W as waitlist: Waitlist
    Registrar->>S: promote(course, waitlist)
    S->>C: hasSeatLeft()
    C-->>S: seat left?
    alt no seat left
        S-->>Registrar: undefined
    else a seat is left
        S->>W: next()
        W-->>S: next
        alt waitlist is empty
            S-->>Registrar: undefined
        else a student is waiting
            S->>C: addStudent(next)
            S-->>Registrar: next
        end
    end
```

///////////////////////////////////////////////////

## Exercise 10

```typescript
enrollAll(student: Student, courses: Course[]): number {
  let accepted = 0;
  for (const course of courses) {
    if (course.isOpen()) {
      const credits = course.getCredits();
      if (student.addCredits(credits)) {
        accepted++;
      }
    }
  }
  return accepted;
}
```

///////////////////////////////////////////////////

## Exercise 11

|#|Line of the diagram|What is wrong|Correction|
|---|---|---|---|
|1|`C->>S: true`|a return should be a dashed arrow but this one is a normal call arrow|`C-->>S: open?`|
|2|`S->>C: seats = seats - 1`|a message must be a call to an operation not an assignment, the service shouldnt change the seats of the course directly|`S->>C: addStudent(student)`|
|3|`S->>E: new Enrollment(student, course)`|the enrollment is created before we know if the course is open so even a closed course would get an enrollment|create it only in the "course is open" path after the check|

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    User->>S: enroll(student, course)
    S->>C: isOpen()
    C-->>S: open?
    alt course is open
        S->>C: addStudent(student)
        create participant E as enrollment: Enrollment
        S->>E: new Enrollment(student, course)
        S-->>User: enrollment
    else course is closed
        S-->>User: undefined
    end
```