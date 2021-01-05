**USE CASE DETAILS:**

**TITLE: Register for classroom:**
Actor: Teacher
**Scenario:**

1. Teacher has to register the account for classroom platform.
2. Teacher and Students can then login the classroom.
Exception:

1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.	
3. User input error.
**Pre-conditions:**

1.	Teacher has a device with internet connectivity.
2.	Teacher is familiar with web browsing.

**Post-conditions:**

Successful: Teacher can register successfully.
Unsuccessful: Due to server problem teacher can-not register the account.
Exception: Stay in the same page if possible.

**TITLE: Creating Class:**
Actor: Teacher:
Scenario:

1.Teacher can Create a classroom as a platform where she or he can provide important materials.

**Exception:**


1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error.

**Precondition:**

1.Teacher has a device with internet connectivity.
2.Teacher is registered.
3.Teacher is logged in.

**Post- condition:**

1.Successful: Teacher can create the class successfully.
2.Unsuccessful: Due to server problem teacher can-not create class.
3.Exception: Stay in the same page if possible.

**Title: Class-Code:**
Actor: Teacher
**Scenario:**

1. Once classroom is created by teacher, class-room code   will be created automatically.
2. Class code uses to invite students to the class.
3. All can always view the class code on the Stream page.

**Exception:**
1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error.

**Pre-conditions:**
1.Teacher has a device with internet connectivity.
2.Teacher is familiar with web browsing.
3.Teacher is registered.
4.Teacher is logged in.
**Post-condition:**
Successful: Has been Created the class code successfully.
Unsuccessful: Due to server problem teacher can-not create the class code.
Exception: Stay in the same page if possible.

TITLE: Sharing the class code to students:
Actor: Teacher
Scenario:
1. Class code uses to invite students to the class.
2. Teacher can do email to the students by sending the classroom link and code.
Exception:
1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error
Pre-condition:
1.Teacher has a device with internet connectivity.
2.Teacher is familiar with web browsing.
3.Teacher is registered.
4.Teacher is logged in.
5. Teacher and Students must have Email account.

Post-condition:
Successful: Email has been sent successfully.
Unsuccessful: Due to server problem teacher can-not send the class code.
Exception: Stay in the same page if possible

 TITLE: Joining the class by code
Actor: Students
Scenario:
1. Students are supposed to join the class by using the Code which their teacher has been provided.
2. After joining the class on one device, has enrolled in that class for all devices with same email account.

Exception:
1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error

Pre- condition: 
1.Students have devices with internet connectivity.
2.Students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account.

Post-condition: 
Successful: Joined the class successfully.
Unsuccessful: Due to server problem students cannot join the class. If students have trouble with link or code, teacher can reset them, or sends students an email invite instead.
Exception: Stay in the same page if possible

TITLE: Students can see their registered courses:
Actor: Students
Scenario:
1. Students can have multiple courses
2. Students can join multiple classes with different class code individually.
3. Students can see their multiple registered courses.
Exception:
1. Handing too many students request at the same time can slow down server.
2. students input error.

Pre-condition:
1.Students have devices with internet connectivity.
2.Students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account

Post-condition:
Successful: Students can see their multiple registered courses at a same time.
Unsuccessful: Due to server problem students cannot login the classroom.
Exception: Stay in the same page if possible

TITLE: Creating new post:
Actor: Teacher, Students
Scenario:
1. Teacher can post any educational information.
2.Information or any query will be added to the class stream.
3. Students also can comment on the post.

Exception:
1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error.

Pre-condition:
1.Students and teacher have devices with internet connectivity.
2.Students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account
6. Teacher is logged in.

Post-condition:
Successful: New post has been posted successfully.
Unsuccessful: Due to server problem new post is unable to be posted.
Exception: Stay in the same page if possible

TITLE: Upload new materials:
Actor: Teacher
Scenario:

1. Teacher can upload class materials like websites, videos, files, etc. to the class.
2. Students can access them easily.
Exception:

1.Handling frequent data can slow server slow.

Pre-condition:

1.Students and teacher have devices with internet connectivity.
2.Students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account
6. Teacher is logged in.

Post-condition:
Successful: New material uploaded successfully.
Unsuccessful: Due to server problem cannot upload successfully.
Exception: Stay in the same page if possible


TITLE: Upload students’ grade.
Actor: Teacher
Scenario:
1.Teacher uploads results on the classroom platform.
2.Final Grade can be uploaded there.
Exception:
1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error.

Pre-condition:
1. Teacher has a device with internet connectivity.
2.Teacher is familiar with web browsing.
3.Teacher is registered.
5. Teacher must have Email account
6. Teacher is logged in.

Post-condition:
Successful: Grade sheet has been posted successfully.
Unsuccessful: Due to server problem post is unable to be posted.
Exception: Stay in the same page if possible



TITLE: Upload the marks of the students:
Actor: Teacher
Scenario:
1. Every assignments or assessment marks can be upload on the classroom.
2. Students can see them.
3. Students can be aware about their future grade on particular course.

Exception:
1.Handling frequent data can slow server slow.


Pre-condition:
1.Students and teacher have devices with internet connectivity.
2.Teacher and students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account
6. Teacher is logged in.

Post-condition:
Successful: Marks have been posted successfully.
Unsuccessful: Due to server problem new post is unable to be posted.
Exception: Stay in the same page if possible




TITLE: Can be taken the exam
Actor: Teacher
Scenario:

1.Teacher upload the ques on the class to take the exam.

Exception:
1.Handling frequent data can slow server slow.

Pre-condition: 
1.Students and teacher have devices with internet connectivity.
2.Teacher and students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account
6. Teacher is logged in.

Post-condition:
Successful: Question has been uploaded successfully.
Unsuccessful: Due to server problem new post is unable to be posted.
Exception: Stay in the same page if possible

TITLE: Students attend in the exam.
Actor: Students
Scenario:

1.Students are supposed to give exams for the promotion of the next class.
2. Teacher uploads the question and according the question, students write the answer and then upload their answer scripts.

Exception:

1.Too many server requests are not controllable for the server.
2. Too many users at a same time can cause server traffic.
3. User input error.


Pre-condition:

1.Students and teacher have devices with internet connectivity.
2.Teacher and students are familiar with web browsing.
3.Teacher is registered.
4.Students are logged in.
5. Teacher and Students must have Email account
6. Teacher is logged in.

Post-condition:

Successful: Student attended in the exam.
Unsuccessful: Due to server problem post is not able to be shown.
Exception: Stay in the same page if possible









 

