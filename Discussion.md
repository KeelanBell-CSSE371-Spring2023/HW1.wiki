# Communication With Client

## Initial Questions - 3/6/2023
**1. "...upload resumes and work samples..."**

Given the system input is a CSV file, how does the client want this accomplished?

**2. "[samples] are rated by SMES..."**

Is their rating system done within the software, or independent of it?

How do the SWEs gain access to uploaded resumes and work samples?

**3. "...[information about intern reqs.]" is gathered..."**

Proof-of-concept shows that companies upload a CSV containing various information, including what they want as minimum requirements for their viable interns. Will they always upload this information this way? How is it updateable and what is the process for when companies have different requirements of different majors, etc.?

**4. "...are matched and assigned interview times.."**

How should this be done via the frontend proof-of-concept? Would you prefer that an email is sent after assignment, or some other form that is most accessible for the client?

**5. "The hiring process proceeds are normal from there."**

To confirm, does this mean that following a match between an interviewer and interviewee, we are no longer involved in the process? In other words, are our responsibilities as far as software go complete once we ensure the matches between the companies and students fulfill the given system requirements in the previous email?

**6. "...[companies] may restrict based on class standing..."**

How should this be accomplished? 

**7. "Each company should be assigned enough interviewees to fill their interviewing schedule."**

How will the software understand the interviewing schedule of each of the different companies? The CSV does not contain this information. Should it be enterable via the proof-of-concept frontend?

**8. Linked List storage.**

Company information is stored in a Linked List. Would the client prefer that student and SWE information be stored this way as well?

## Answers from Client - 3/7/2023

**1. This is out of scope for this part of the problem. We are focused on the matching portion of the process.**

**2. This is also out of scope.**

**3. Uploading/updating data is out of scope. Create the proof of concept using the sample data under the assumption the data already exists.**

**4. Assigning interview times is out of scope.**

**5. The post-match portion of the process is out of scope.**

**6. Company data will have preferred standing in each position. I have attached data with this information.**

**7. Instead of working from scheduling info, assign a maximum of 10 students to each company.**

**8. This is not necessary, but feel free to do so.**

