## Week 1:
•	**What do I want to learn or understand better?**
o	I want to further develop my technical knowledge, with emphasis on getting a LAMP-server up and running with a database and backend to support the application’s front-end. I also want to learn the basics of scrum, since that is a blank for me. Project lead/similar is a position I envision myself ending up in when I’ve grown up, so this is obviously critical knowledge.

•	**How can I help someone else, or the entire team, to learn something new?**
o	I can share my technical knowledge since a few have very limited knowledge of webapps. 

•	**What is my contribution towards the team’s use of Scrum?**
o	I will suggest epics and stories, primarily for the backend, and be active in the group when we plan for the next weeks sprint.

•	**What is my contribution towards the team’s deliveries?**
o	I will contribute to the backend, both with my own code as well as overseeing the code that others add before we push it to the main git. So far, I have gotten a LAMP-server up and running on Amazon Web Services with a basic configuration.


## Week 2:
•	**what do I want to learn or understand better?**
o	Last week I learnt a bunch more about how to set up a LAMP-server and I feel like I have a better understanding of how the scrum process works. We had too few stories this week and the description of tasks needed improvement.
o	I need to understand Git better, how to handle multiple branches and doing pull requests. 

•	**how can I help someone else, or the entire team, to learn something new?**
o	Same as last week, I’m happy to help where I can. This week I showed some code snippets and tried to describe their functionality to other team members.

•	**what is my contribution towards the team’s use of Scrum?**
o	This week I acted as the scrum master and guided us through the meeting. I try to be active when it comes to making new stories and setting up the Clubhouse website.

•	**what is my contribution towards the team’s deliveries?**
o	I did the server-side code for the hello-world functionality, which included configuring the LAMP server, setting up the database and make a rudimentary representation of a trip from which I then read a trip and forwarded it to frontend. I also set up the server to automatically pull data from the git repo whenever something is pushed to master.
o	Next week I will focus on getting the database more robust, with correct data types. 

## Week 3:
• **what do I want to learn or understand better?**
o	We still need to get better at the scrum-process and how to divide tasks so that they make sense and give a clear sense of what we need to do and what the priorities are.
o       We had far too many tasks this week

•	**how can I help someone else, or the entire team, to learn something new?**
o	Same as last week, I’m happy to help where I can. 

•	**what is my contribution towards the team’s use of Scrum?**
o	Overall input to stories and tasks, try to get better at defining tasks on a lower level. 

•	**what is my contribution towards the team’s deliveries?**
o	I did the server-side code for reading some database-entries and delivering them to the frontend with proper headers and formatting. I also set up remote access to the database in order for us to more easily run our own, local servers during testing. This took much more time than expected because of unknown errors when trying to add users to the database and grant them permissions.
o	Next week I will focus on getting message handling up and running properly and conforming our server to a REST-environment. 


## Week 4:
•	**what do I want to learn or understand better?**
	
**Retrospective:**

o       We tried making the user stories clearer this week but since we were told we couldn't incorporate technical/non-user-oriented tasks the whole process was made very difficult. Last week we were instead given instructions that it was ok to do that, so hopefully it will be more clearer what is being worked on going forward.

o       We had a better amount of tasks this week and the layout was somewhat better. We didn't have to add upon old stories as we did previously in order to progress. 
        
**Next week**

o       My task for next week is to make an input-validation system and an associated system for returning error messages when an erronous request is given. I need to read up on standards in such systems. 

•	**how can I help someone else, or the entire team, to learn something new?**

o	Same as every week, I’m happy to help where I can. 

•	**what is my contribution towards the team’s use of Scrum?**

o	Overall input to stories and tasks.

•	**what is my contribution towards the team’s deliveries?**

o	I fixed some new CORS-errors that appeared when we started working with POST-requests.
o       I also troubleshooted and finalized the /trips/ API endpoint. Besides error-codes, I think it is as done as it can be right now. 
o       We needed to clean up old code and files from the repo - so I did that. 

## Week 5:
•	**What do I want to learn or understand better?**

**Retrospective:**
I managed to create a working system for returning messages corresponding to faulty input. I used a library called Beberlei/Assert which made it easy.
 
I also had to set up HTTPS on the server for the netlify-integration to work. The linux distribution that is used by AWS (which hosts the server) doesn’t supply or offer a version of the “a2ensite”-program which basically all other distributions include, which made things more complicated to get working. I did however get it up and running in the end. This kind of knowledge, which is very specific to a certain system, does not feel very rewarding to learn.

**Prospective:**

Next week we will work on integrating the booking system. I expect this to require some more advanced knowledge about how to set up databases, with relational entries and such. I have done this previously, but only in proprietary systems and not working directly with a database. 

•	**how can I help someone else, or the entire team, to learn something new?**

We are working very separately from each other and I feel like this is having a negative outcome on learning for the group. Me, personally, I still feel like I learn while I work – but with the experience level being so uneven in the group, the low tempo we have as a whole with developing is still hindering our learning. Maybe if we divided the deliverables to more than one person, which we generally do as it is now, we could progress faster.
 
A few members of the group are also having severe problems using git, I have suggested using the Github desktop application, but it did not seem to help. Another member suggested doing smaller changes between commits, that did not seem to work either. We are losing tons of progress because of this but I'm not sure how to help.

•	**What is my contributions towards the teams use of Scrum?**

I believe we have arrived at a level where the stories are making a lot more sense. They are more concise, and the acceptance criteria are proving important for us to know what to do. Last week I suggested that we make it a priority to be able to demonstrate all development at the end of each sprint, which we did, and which was appreciated by the group. It made us feel more like a group and less like individuals. For next week I have suggested that we get some clarification from the TA as to what we are doing wrong with the use of Epics, since they are essentially superfluous to us now. 

•	**What is my contribution towards the teams deliverables?**

Answered this in the retrospective of question 1. 




## Week 6:
•	**What do I want to learn or understand better?**

**Retrospective:**

Developing the booking system went fine. I made it a priority to keep my code decentralized from the main api.php-file since co-working with that has caused some unneccesary work with merging file. I chose to work very pragmatically since we are nearing the deadline for the project - instead of doing an advanced database setup with relations and such I simply copied the auxillary data that was required upon creation of new database entries. This is not the best method and introduces some technical debt since having copies of data could mean that some instances are updated and some are not, but in the scope of this project and in the context in which it was done I feel like it was a worthwhile sacrifice. I have tested it extensively with an html-file I developed myself and there were never any issues.

Doing this gave me time to work on some issues with HTTPS/SSL that were introduced when we started using the Netlify-website. It does not support working over HTTP, which we were intending to use, and hence I had to work together with Emil to get the server configured to ba able to respond to such requests. This, unfortunately, turned out to be a tricky thing to solve and I will have to continue work on this next week.

**Prospective:**

Next week we are making it a priority to get HTTPS up and running, and if I have time when I am done with that I will solve improve the implementation of the booking-system to avoid the duplication of data.

•	**how can I help someone else, or the entire team, to learn something new?**

I have tried to be more active in having calls with people and to encourage teamworking.

•	**What is my contributions towards the teams use of Scrum?**

We are overall happy with the stories now. I suggested that we should have a "live" standup-meeting next week to see the difference between those and Alice. It also fits well now because there are overall more dependensies between us right now.

•	**What is my contribution towards the teams deliverables?**

As previously, answered in retrospective.

## Week 7:
•	**What do I want to learn or understand better?**

**Retrospective:**

This week was initially spent on trying to fix HTTPS/SSL, however we quickly decided that we were too close to deadline to keep pushing for it since we saw no solution in sight. We will fall back on running the frontend-server locally while demonstrating. Most of the time was spent on fixing bugs that appeared when the last parts of the app were integrated. I feel like we worked well this last week, the communication improved. I think this might be simply because we feel more as a group, something which would have happened much faster sans Corona and con IRL-meetings. Teambuilding is something companies spend a lot of money on and I understand why.

Lots of time and effort was lost on HTTPS/SSL. It feels like too simple of an analysis to say that we did this wrong. We did perform full-stack test with HTTPS enabled and it worked perfectly fine, and I don't believe trying out every single feature of a cake-layer before even deciding what the pieces will be is not the correct way to work either (it failed when we tried to send cookies over HTTPS, while other data worked fine). In my mind, this is something that gets improved with experience in programming - the bulk of us are still inexperienced with most of the tools we are using, and seeing into the future to foresee this kind of problem should be extremely difficult for anyone.

We did manage to finalize the app in order to demo it without any last-minute rush, by sacrificing the public server. I find that this was a reasonable solution.

**Prospective:**

Next week is all about the presentation, the app is as functional as it will be on D-day (demo-day). 

•	**how can I help someone else, or the entire team, to learn something new?**

I have previously received very positive response regarding my presentation-technique, and I hope I can convey some of it to the other members.

•	**What is my contributions towards the teams use of Scrum?**

The "live" standups were a good idea and we had two of them this week. I feel like Alice The Bot was a great compliment - however we should have perhaps have had one or two standups live per week. 

•	**What is my contribution towards the teams deliverables?**

As previously, answered in retrospective.