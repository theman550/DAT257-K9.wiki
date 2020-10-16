# Team reflections
## Week 8

Skulle testat bättre, inte bara testa lokalt utan mer globalt i ett demosammanhang.  

 

I sluttampen nu kändes det som att vi frångick agile. Mycket fokus var på att få backend och frontend att kommunicera.  

 

Identifierade de fel som är kvar på båda frontend och backend som behövs att fixas  
 
Skulle behövt integrationstester på backend, helst CI tester genom GitHub. På så sätt skulle buggar som påverkat grundfunktionalitet fångas redan vid PR. CI tester inklusive unit tester fungerade väl på frontend. 

 

Det vore bra att kommunicera premisser som olika saker man tänker göra kommer att kräva, t.ex session kräver cookies. Fetch kräver https osv. På så sätt hade vi upptäckt problem med session cookies tidigare och gått över till annat autentiseringsflöde istället för att hitta på vårt egna. 

 

Haft två servrar, en för utveckling och en stabil version för att testa enklare.  

 

Är postman värt som testverktyg(funkar alltid, väldigt förlåtande) 

 

Skulle varit tydliga tidigt om att https skulle krävas om man tänkte använda det.  

 

Problem på grund av att vi inte hade någon erfarenhet av rest api så tester var inte uppenbart direkt. Exempelvis, id-specifika routes om returnerar en rad jämfört array. Mer konsekventa namn i REST standard för kolumner samt resurs namn. Exempelvis, primary key i varje tabell alltid ska ha namnet id. Include/expand funktionalitet för att undvika flera förfrågningar. 
 
Borde haft mocks från start på frontend. Användbart då backend ligger nere. 

 

Skulle haft något bättre sätt att kommunicera, många problem som tagit onödigt lång tid att fixa som skulle kunnat lösas lättare. Vi har bara jobbat på distans och det hade behövts komplementerats med något extra verktyg för bättre kommunikation.  

 

Bättre på att uppdatera våran api dokumentation i backend.  

 

Bättre på att använda github issues.  

 

Vi borde gjort iterativa mockups. Mycket tid har gått åt till att fixa till designen eftersom alla har haft olika idéer om hur det ska se ut. Det hade varit bättre att gå igenom mockups tillsammans under sprintmötena och klubba en design. 

## Week 7

Oklart hur vi ska räkna ut test coverage kpin, vad är 100%, borde definerats från början på något sätt eller använt en annan kpi. 

Vi väljer att definiera tester av backend till att vi kan använda funktionerna som de är  

Vi har haft individuellt ansvar på att skapa tasks utifrån acceptance-kriterierna, vi känner inte att det har funkat optimalt.  

Alice har blivit mer givande efter att medlemmarna började skriva mer utförligt. Man får bättre överblick över vad som händer, och ser att något händer. 

Nästa vecka ska vi ha ett “riktigt” standup-möte för att se skillnaden mot textbaserat.  

Vi väljer att inte skriva ner buggar/annat som behöver lösas i Clubhouse utan som ett Issue i github. Då får alla notiser om det är något som är trasigt och vi kan hålla oss till endast nya features i Clubhouse. 

## Week 6 

Skriv i rapporten om varför vi inte har testat mer i backend(testa grundfunktionalitet kändes onödig/time consuming utan värde). 

Tänka på att vara tydlig i acceptans kriterierna. 

Definiton of done ska kunna appliceras för alla user stories under alla EPICS för hela projektet. 

Under demo märkte vi att mockupen inte följdes och det kunde fixas. 

Skriva om user-story kpi, där vi estimerar tasks också så att vi kan använda burndownchart etc. 

Reflektera över varför våra epics inte fungerar så bra. 

Skulle skrivit alla user stories direkt i början av projektet.  

Tårtmodellen ger oss en hel osäkerheter och vi är tveksamma till att detta är en bra modell. 

Test för api/resurserna/  

## Week 5:
Ha tydliga acceptans kriterier istället för flytande/svagt definerade kriterier. 

Våra stories var tydligare den här veckan. Acceptanskriterierna gjorde så att slutmålet var mer konkret och titlarna var mer tydliga med vilken funktionalitet det skulle bidra med till produkten. Great success! 

Vi lyckades demonstrera de flesta av våra framsteg vilket var givande för gruppen. Det var mycket lättare under sprintmötet att komma fram till snabba beslut när vi hade demo och samtidigt definiera nya user stories utifrån det. Vi såg mycket lättare brister i appen när något inte följde designmönstret och/eller funktionalitet etc. 

I början hade vi fler epics, vilket hjälpte oss att få en bättre överblick på framtiden för appen. När vi sedan bantade ner detta för att få till det i stories istället känner vi att den överblicken försvann. En anonym gruppmedlem hade helt glömt att vi skulle ha ett bokningssystem till exempel, och det är ju synd när sånt händer. Vi känner att epic-nivån är väldigt ogivande i nuvarande tillstånd. 

Frågor till handledaren: 

* Feedback på user stories 
* Fungerar våran backlog? 
* Är det meningen att man ska skapa en stor andel av alla user stories i början av ett projekt? 
* Våra epics är mycket ogivande som de ser ut nu. Vad skulle vi ha gjort?

## Week 4: 

Bli mer effektiv att hantera pull requests. Vi ska snabbt iterativt lösa test/lint problem vilket i följd låter oss att merga tidigare. Genom att merga tidigare minskar vi väntetiden för andra gruppmedlemmar vars kod är beroende av framtida merges. Det låter även repo-ansvariga ge feedback på implementation gentemot kod misstag, exempelvis fel indentation osv. 

Tillåtet att ha user stories som inte skapar värde för produkt ägaren vid behov. 

Vi behöver kunna demonstrera framsteg efter varje sprint för att ha ett underlag inför nästa sprint. Många saker är “färdiga” men vi har inget sätt att se det. 

Vi tycker fortfarande att det är svårt att få till en bra balans på user stories. Antingen blir de för stora eller för små. Det känns som att det är något man lär sig av erfarenhet. Det är också av samma anledning svårt att veta vad som ska vara tasks. Några i teamet tycker också att våra stories har varit för otydliga. 

Vi har också märkt att det är svårt att få in hela tårtbiten I varje user story, vissa stories som t.ex. navbar är endast på frontend. 

Vi har märkt att våran KPI test-coverage ger dålig effekt för backend och är väldigt svår att avgöra/oanvändbar. 

Vi insåg att fylla I alla frågor från mallen vid team reflection inte gav oss något värde och övergick till detta formatet istället. 

Vi har märkt att user stories kan ses över längre intervall som en vertikal tårtbit även om den under en sprint blir horizontell för att frontend/backend tar olika lång tid för utveckling. 

Frågor till handledarmötet: 

Har han läst denna reflektion? 

Hur hanterar man ofärdiga user stories? 

Lägger man till tasks till gamla user stories? 


## Week 3

### Customer Value and Scope 
#### the chosen scope of the application under development including the priority of features and for whom you are creating value 
We realised that we should focus more on user stories with higher priority and not work on too many different user stories simultaneously and rather focus on doing one or very few user stories properly. 

#### the success criteria for the team in terms of what you want to achieve within the project (this can include the application, but also your learning outcomes, your teamwork, or your effort) 
The success critera is the same as last week. 

#### your user stories in terms of using a standard pattern, acceptance criteria, task breakdown and effort estimation and how this influenced the way you worked and created value 
Some of us felt that there was to much to do this sprint, so we decided to scale down a bit. We wrote more clear tasks for the next sprint. 

#### your acceptance tests, such as how they were performed, with whom, and which value they provided for you and the other stakeholders 
Same as last week. 

#### the three KPIs you use for monitoring your progress and how you use them to improve your process 
Same as last week although we have decided to calculate our user-stories KPI a bit differently. Now we calculate then percentage of tasks that were completed multiplied with the estimated points for that user stories and then we add together the values for all user stories.  

### Social Contract and Effort 

#### your social contract (Links to an external site.), i.e., the rules that define how you work together as a team, how it influenced your work, and how it evolved during the project (this means, of course, you should create one in the first week and continuously update it when the need arrives) 

We created a social contract the first week and submitted it to our repo. The social contract was then considered a work In progress and included means of communicating.  

If the group members or if the supervisor deems changes necessary we will expand the contract. So far no changes have been put forward but it is something the group should bring up in the next meeting with the supervisor.  

#### the time you have spent on the course and how it relates to what you delivered (so keep track of your hours so you can describe the current situation) 

We spent some time and things were done. 

### Design decisions and product structure 

#### how your design decisions (e.g., choice of APIs, architecture patterns, behaviour) support customer value 

Same as last week essentially. The frontend team have started to work with a module called “styled-components”. “styled-components” is more-or-less an abstraction over CSS which helps keep code DRY. Furthermore, it simplifies reusing existing styles in different components. 

#### which technical documentation you use and why (e.g. use cases, interaction diagrams, class diagrams, domain models or component diagrams, text documents) 

About the same as last week. Except Jacob has filled in a spreadsheet over the possible API endpoints which we intend to use until the API is fully REST. This week we plan to incorporate these endpoints in a global configuration on the frontend. The spreadsheet along with the configuration will eventually save us time since we no longer will have to explicitly communicate endpoints and their expected inputs/outputs. 

#### how you use and update your documentation throughout the sprints 

About the same as last week, we use our documentation to make sure communication between frontend/backend is done correctly and we have updated our documentation to contain an extra excel document to keep track of functions, urls, error codes and a few other data points. 

#### how you ensure code quality and enforce coding standards  

See last week, we ensure code quality by doing test for our work before we push it to  the master and use eslint as well.  

### Application of Scrum 

#### the roles you have used within the team and their impact on your work 

See last week, we have added a new role PR responsible, which assigned to two members, the main task is to review the code, ensure that the code meets the standard requirement, and discuss the potential modification, then merge it with the main part of the project (master). 

To have such a role like PR is very important for the team and it improves our work by reducing the bugs, and don’t block the other member to stuck with errors made by other members, as summary it speeds up the code review and considered as the last defend line before approving the code  

#### the agile practices you have used and their impact on your work 

Test driven development: it’s hard to see the value of this now, but hopefully it will prove to be valuable later when more code is added. 

#### the sprint review and how it relates to your scope and customer value (Did you have a PO, if yes, who?, if no, how did you carry out the review? Did the review result in a re-prioritisation of user stories? How did the reviews relate to your DoD? Did the feedback change your way of working?) 

We didn’t have a product owner. We decided to continue working on the same user stories and just add tasks to those because we felt we worked more horizontally than vertically, relating to the cake-metafor. 

#### best practices for learning and using new tools and technologies (IDEs, version control, scrum boards etc.; do not only describe which tools you used but focus on how you developed the expertise to use them) 

We focused a lot on getting continuous integration and deployment to work this week. CI now checks code formatting and runs all tests each time a pull request is made. 

#### relation to literature and guest lectures (how do your reflections relate to what others have to say?) 

We didn’t have any lectures this week, but read up a bit on the agile practices to see if we’re doing right. 

## Week 2
### Customer Value and Scope 

#### the chosen scope of the application under development including the priority of features and for whom you are creating value 

The scope of the application is to provide users with a way to share their planned rides with other users so as to enable simple carpooling. It will feature a LAMP-server to provide backend functionality and a frontend written in REACT which can be accessed through any web-browser.  

Features include, in order of falling priority: 

Sharing rides 

Browsing rides as a list 

Reserving seats in a ride 

User login functionality 

Reviewing users 

Browsing rides on a map  

Customer value includes: 

The supplier of services can save money and find new friends. 

The user of services can avoid contamination of viruses by staying off of public transport. 

The world will have fewer cars going places with more people, hence reducing emissions. 

#### the success criteria for the team in terms of what you want to achieve within the project (this can include the application, but also your learning outcomes, your teamwork, or your effort) 

This was achieved. 

#### your user stories in terms of using a standard pattern, acceptance criteria, task breakdown and effort estimation and how this influenced the way you worked and created value 

We only had one user story, hello world, which was pretty easy to estimate. This was not enough work for everyone though, so the rest had time to do tutorials of the technologies we are going to use. 

#### your acceptance tests, such as how they were performed, with whom, and which value they provided for you and the other stakeholders 

No acceptance tests this week as we had too few user stories. 

#### the three KPIs you use for monitoring your progress and how you use them to improve your process 

This sprint we got our first measurements which was hard to estimate. The one user story got done which generates 2 points. This will probably make the velocity very low because of only one user story. Everyone had a stress level of 2, which indicate everyone had something to do.  

### Social Contract and Effort 

#### your social contract (Links to an external site.), i.e., the rules that define how you work together as a team, how it influenced your work, and how it evolved during the project (this means, of course, you should create one in the first week and continuously update it when the need arrives) 

 
There is a survey (Links to an external site.) you can use for evaluating how the team is perceiving the process and if it is used by several teams it will also help you to assess if your team is following a general pattern or not. 

We added more people to be responsible for pull requests. 

#### the time you have spent on the course and how it relates to what you delivered (so keep track of your hours so you can describe the current situation) 

There was lots of research done this week to get up to speed on the different technologies, which took most of our time. The one user story, hello world, got delivered. 

### Design decisions and product structure 

#### how your design decisions (e.g., choice of APIs, architecture patterns, behaviour) support customer value 

We’ve chosen to split the project into two traditional codebases’, frontend and backend. For frontend we’ve decided on React, for backend a REST API powered by LAMP. Our thought process initially was to reach an agreement between the frontend- and backend team on how data is modelled and how it’s accessed. 
 
In relation to customer value, REST, is a standardized format on how to define routes and what in turn to expect. With a standardized format we provide what’s expected in the case of the API ever going public, and third parties decide to develop their own clients. It also simplifies team communication, as the different teams has explicit expectations on the others. For example, endpoint for sending a request to create a user is already established by REST. 
 
Choosing React came from the need to write maintainable code through reusable isolated components. Isolated components enable the team to work in parallel without interference. Furthermore, React itself defines implicit conventions on how to structure code which further emphasizes maintainability. Then each team member has a rough understanding on how to write components, services, and design compared to writing the app in vanilla JavaScript. 

#### which technical documentation you use and why (e.g. use cases, interaction diagrams, class diagrams, domain models or component diagrams, text documents) 

A text document for every user story with a short text about what each public function does, in parameters, return value. Why? For easier usage of functions created by someone else.   

Datamodels is documented as they are saved in the database in datamodels/ in github 

Rest API is used for urls and communication. 

#### how you use and update your documentation throughout the sprints 

Documentation of the data models are stored in github and are used for database design and UI formular design. If you need to update this you need to bring it up during a sprint meeting since it affects everyone’s code with motivation of why it should change. 
Rest API for structure of urls and different http methods synchronization. 

#### how you ensure code quality and enforce coding standards 

Code quality is ensured by an another person code reviewing the code that someone uploads before merging it to master. 

We are using lint to help ensure coding standards and also have a readme in github with some information about standards used. 

  

### Application of Scrum 

We have decided to use  

#### the roles you have used within the team and their impact on your work 

 

We have decided to use scrum master role by selecting one team member every week so all the team members will experience how the roll looks like, what it means to be scrum master by deciding the meeting roadmap and structure, going through the user stories, and ensure to deliver them at the estimated time. 

#### the agile practices you have used and their impact on your work 

We have decided to use the Agile iterative development. 

Agile method shows us a new definition of project managing. It determines a project scope and defines products owner requirement by thinking from the product owner perspective, it helps the team to overcome the obstacles, and getting rabid feedback from each other. 
