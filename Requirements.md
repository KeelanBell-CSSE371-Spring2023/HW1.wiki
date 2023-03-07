## Email from Client

From: client1.csse371@gmail.com

Hi!

My name is Addison Turner, and I’m working for a startup that’s trying to disrupt the Career Fair model currently used by many academic institutions. From a previous role, I knew some members of the Rose-Hulman Career Services office, and they suggested I reach out to you as we test out some ideas for new
business.

Companies often spend a lot of time interviewing candidates who don’t really meet their needs. At the same time, many students are still working on their networking skills and aren’t able to utilize a Career Fair to its greatest potential. Our goal is not to fully eliminate Career Fairs, but to provide additional access to and streamlining of parts of the process.

Our new process would go like this:

1. Students upload resumes and work samples to the system.
2. Samples and resumes are rated by SMEs (subject matter experts, such as professors or industry professionals).
3. Information about what companies are looking for from interns is gathered.
4. Companies and interns are matched and assigned interview times.
5. The hiring process proceeds as normal from there.

The first step is to work out whether or not it’s possible to match student with companies the way we
plan to. That’s where you come in. The SMEs will be asked to rate (1-5 with 5 being highest) student
resumes and sample work based on, we’ll say 5, categories that are still TBD.
Companies will then be asked to provide their preferences for each category before a student receives
an interview. For example, a company could say Category 1 must be at least a 2 and Category 3 must be
a 5 for us to interview a student. This information is then used to recommend students for companies to
interview.

Here's a bit more detail on what we’d like the proof-of-concept version to do:
* Output of the system is a mapping of companies to the students they are recommended to interview with.
* The application will take in the following files:
  * Student CSV, containing name, major, and year of each student.
  * Company CSV, containing name, majors for interviewees, and minimum requirements for students for each category.
  * SME CSV, containing the student name and rankings for each category.
* Companies may choose to restrict possible interviewees by their standing at Rose (FR, SO, JR, SR) and the student's major.
* All students must be assigned at least one interview.
* Each company should be assigned enough interviewees to fill their interviewing schedule.
* All companies must be assigned at least five students.
* The company information should be stored internally in a Linked List for fast search.
* The system should be built in Java and run from the command line.
* All rules specified above must be met.

We’re really excited to get this proof of concept up and running as we continue work on other parts of the process.
My email address was provided to your professor. They said it would be available to you on your Noodle? Moodle? page. Something like that. If there any questions, please let me know!
-Addison Turner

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

