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

## Questions After Initial Revision

Hello, Addison! 

Progress on your project has been going well so far. However, I wanted to contact you in regards to a couple more questions and clarifications I have about the functionality of the project.

Please answer these in no rush, at your earliest convenience. I appreciate your cooperation in building this software.

1. When you mention the output of the system being a "mapping of the companies to the students they recommended to interview with", what do you mean by this? Is it possible for you to elaborate your ideal form of output?
As of right now, the software is outputting the matching to the console, like so:
If you would like it done differently, please let me know and I would be happy to accommodate your request!

2. Something I noticed when I was implementing the matching logic was how there were some cases that there simply were not students left to match with companies. For example, if all of the CS/SE recruiting students had been assigned interviews, but there were still remaining CS/SE hiring companies. How would you like to handle this situation?
3. Subsequently, how would you like to proceed with grouping majors together? That is, since each company only contains one major they are looking for, how should we determine which majors are close enough to recommend for companies?
4. Do you have another way to differentiate students uniquely, like a student ID number of some form? Or, would you have a preferred method of handling when students have the same name exactly?
5. As far as class standing goes, it is common especially in the engineering disciplines for students determined to be "Y1" or freshmen by class actually having enough credits to deem them a sophomore or junior (Y2 or Y3) by credits in their institution. How would you like to handle this possibility within the software?
6. As far as your requirement to use a LinkedList for quick search, may I ask what the core problem you're trying to fix with that implementation is? Ultimately, I want to ensure that the cause of the problem you want to fix is finished in the most efficient way possible, whether that be a LinkedList or a different implementation.

Thank you in advance for your cooperation in this matter.

Best,
Keelan Bell

## Answers from the Client - 3/14/2023

**1) Print output to the screen, with the company name in [] brackets, followed by their recommended students, one on each line. Then an empty line, then the next company name in [] brackets, followed by students, etc.**

**2) How about this? Do your best to place as many students with as many companies as possible meeting as many rules as you can, giving precedence to the rules we’ve already discussed. Then at the end, have a list of interns you could not place, along with a list of companies with no students (if applicable).**

**3) You can assume companies are not looking for similar majors. They will only be looking for the major they specify.**

**4) Use the email of students as an identifier to be used. I have attached data with the email and SME information.**

**5) Use standing rather than year. I have attached data with the standing of students.**

**6) Regarding the linked list, we need the algorithm to scale well with a large number of companies so we need an efficient data structure for the algorithm to use so it will be fast.**


