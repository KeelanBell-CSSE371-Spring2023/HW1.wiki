### March 6th, 2023

Spent time in class going over the basics of software requirements engineering (SRE). We were also given time to read the problem statement and ask questions as needed.

Read through the initial email from the client and went through developing a first round of questions to see the extent of the proof-of-concept deliverable.

### March 7th, 2023

Decided implementing a three-layer architecture would be easier if this software were to ever need to grow, especially considering that we need to write code. 

I realized that my implementation with the original three layers (data, domain, presentation) was fine, but presentation was having to communicate with data. This is obviously not okay, so I did some research into another layer called the "service" layer that handles that communication so that the presentation layer doesn't have to do it.

Adding my justifications and thought process here so that I have an easier time finding where I misunderstood in the future.

* **_Presentation Layer_**
  * The presentation layer contains the classes that interact with the user and present information to the user.
  * Matchmaker: This class is part of the presentation layer, as it handles the interaction between the user and the system. It takes input from the user and presents output to the user.

* **_Service Layer_**
  * The service layer contains the classes that contain the business logic of the system, and interact with the data access layer to manipulate data.
  * MatchmakingService: This class is part of the service layer, as it contains the business logic of the system. It interacts with the data layer to retrieve and manipulate data, and presents it to the presentation layer for display to the user.
  * The services that MatchmakingService uses, like the loading services for companies, students, and the SME ratings, are in this layer as well.

* **_Domain Layer_**
  * The domain layer contains the classes that define the data structures and properties of the objects that are used in the system.
  * CompanyInfo: This class is part of the domain layer, as it defines the **CompanyInfo** object and its properties and methods.
  * StudentInfo: This class is part of the domain layer, as it defines the **StudentInfo** object and its properties and methods.
  * RatingsInfo: This class is part of the domain layer, as it defines the **RatingsInfo** object and its properties and methods.

* **_Data Layer_**
  * The data layer contains the classes that provide functionality for reading and writing data to and from the system.
  * _CSVReader_: This interface is part of the data access layer, as it defines the contract for reading data from a CSV file.
  * CompanyCSVReader: This class is part of the data access layer, as it implements the _CSVReader_ interface and provides functionality for reading **CompanyInfo** objects from a CSV file.
  * StudentCSVReader: This class is part of the data access layer, as it implements the _CSVReader_ interface and provides functionality for reading **StudentInfo** objects from a CSV file.
  * RatingsCSVReader: This class is part of the data access layer, as it implements the _CSVReader_ interface and provides functionality for reading **RatingsInfo** objects from a CSV file.

We will find out later if this work is all for nothing or what lol. 

### March 9th, 2023
* Continued working on the code. Made progress with implementing the service layer and learning more about the role that it plays.

### March 10th, 2023
* Separating all of the files early has PROVEN USEFUL. When editing things according to specifications or adding functionality little by little (just for my sake as a developer), it has really made my life easier to separate the things how I did. 

At the point of turning in for initial review, I have functionality to match the students based on year and major. I have not added categorical analysis and sorting yet, but I plan to. Right now, the console printout should look something like this.

Company: Nicolas-Hills
  Student: Seline Reach (CS, FR)
  Student: Anet Bellward (CS, FR)
  Student: Olly Dunwoody (CS, FR)
  Student: Brocky Antushev (CS, FR)
  Student: Kerrie Renad (CS, FR)
  Interviewing 5 students for Nicolas-Hills...
Company: Gusikowski, Waelchi and Bashirian
  No students available for this year, looking for other years...
  Student: Caprice Gilbride (SE, FR)
  Student: Sisile Seakin (SE, FR)
  Student: Joan Placidi (SE, FR)
  Student: Jolyn Kanzler (SE, FR)
  Student: Carolynn Buggs (SE, FR)
  Interviewing 5 students for Gusikowski, Waelchi and Bashirian...

etc.

As of right now, the name of the csv file is hardcoded (yes, I know), into the service classes. I am currently figuring out the best and most efficient way of removing that, as well as dealing with non-CSV files.