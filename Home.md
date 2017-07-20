Welcome to the MentalHealth wiki!
## 07/20/2017
In the past 4 days, Jiyoung and I were working on assigning subcategories to symptoms and evidence in different categories. We also wrote the questions that we are going to ask clinicians in the interface based on the subcategories we created. 
I have been thinking about how the interface should work this afternoon. Here is what I have think of: 
1. The clinician will first click on a domain
2. and then he/she/they will click on a category
3. there will be questions listed for that category, and the clinicians need to answer at least one of them in order to return any diagnosis...
4. for each question, there are three options : yes, no, skip
5. if the clinician click on "yes", the symptoms and evidence that meet the subcategory will be returned. And the possibility of all the diagnosis involving those symptoms and evidence need to be recalculated. 
 (Calculation: for example, if diagnosis F40 has 5 symptoms, each symptoms will represent 20%. The total will be 100% and all diagnosis begin from 0 %. When clinician click yes to any of the symptom, there will be 20 percent added to the possibility of that diagnosis. If the clinician click no, there will be a 20 percent decrease to the possibility of that diagnosis. It is possible that the possibility indicator is negative. All the diagnosis with indicator below zero will be categorized as least possible).
6. if the clinician click on "skip", no calculation will be processed.
* there should be a button for clinician to clear all the information that has been entered. 
*whenever a choice has been made, the computer should recalculate the possibility of each diagnosis. 



## 07/14/2017
Finding themes in each category (probably will finish this on Monday.

## 07/12/2017
We figured out how to change the color of the photo that we wanted to use as our background for the title. Since I don't know anything about the CSS and only knows a little about html, I spent most of the day learning online courses about CSS.
We also decided what fonts and color themes we should use for our website. 

## 07/11/2017
After discussing with Jordan, we had a clearer view of how should we design the interface. We will have clinician first click on domain and choose one category. Then the computer will ask clinician questions based on the category. After getting enough information about that specific category, the computer will narrow down possible diagnosis. It will show 1-3 most likely diagnosis, multiple possible diagnosis, and diagnosis that are not possible based on the information the clinician has given. 

## 06/13/2017
After talking to Jordan, we decided not to first consider about how to change index in the relationship file into specific information. We will have MySQL to store data, HTML as the front-end(browser), and python+flask as the connector. The Webpage will record the userInput/Action, and send the signal to the python program. The python program will translate user's input into command to request corresponding information in the MySQL database. 
We spent much time separating relationship file into multiple files according to the relation types. After creating a local connection in MySQL, we managed to connect it with python.

## 06/12/2017 
Since we are done with data wrangling, now we are working on writing the program to first combine the two datafile (relationship +dataset) and then convert it into json. The last time I worked with python was 1 and half year ago, so I went on a small tutorial for python last Friday and recovered my python skills(maybe). 
Jiyoung and I worked on writing a program to combine the two datafile. We used sections of our data to test the program and it worked pretty well. However, its got some problems when we tried it on our whole datafile. 

## 06/08/2017
Yeah! I completed my 800 rows! (Lucy helped me with 60 rows also) 
I also have done something for the survival center project and updated my wiki for that project.

## 06/07/2017
Finished another 200 rows again!!
Jordan's friend Georges came to see us today. We are very impressed by his suggestions given to our projects. I wish I can take his class in UMASS, but his class only open for graduates students.

## 06/06/2017
I complete 230 rows today. What an achievement..
There are plenty of rows. Our big problem right now is that many symptoms are repeated in different diagnosis and chapters. Since we are working on different sections, we should always check whether the symptom has already been indexed by other people in the file.

## 06/05/2017
Monday!!!
In the morning, we fixed all the empty lines in the file we were working on last week(BRAVO!!). Now we are creating a new file. Rather than having a long and wide file, we are going to have a skinny version of it. 
It is similar to what I have learned in data structures. Every piece of information will become a node, and they are connected with each other through edges we wrote in a file storing all kinds of relationships. By using "From" and "To", we are creating a directed graph, and thus its also easier for us to demonstrate the hierarchy of information. For now, we ignored the specifier and only created the file based on basic information( including evidence, symptom, duration, number of evidence required, ageOfOnset, chapter, category....). The benefit of doing so is we can now have a simpler data file. For instance, we can have one single type of duration referring to different symptoms who have same duration.
Rather than working on sections we were working on last week, we decided to have people working on different portion of the data, so they can do somewhat of proofreading while creating the new file.
Goal of the week:
1. complete the new data file (my part is from 1st to 800th row)
P.S: We are running out of snacks again :(



## 06/02/2017
The Neurocognitive Disorder is more complicated than I thought. Lucy and I spent most of the time working on different kinds of major/mild neurocognitive disorder. I also was able to help Kelly to finish specifiers for major depressive orders. 
There are a few important thing we have decided:
1. We decide to ignore the code that is leading to possible rather than probable diagnosis.
2. For all the mild neurocognitive disorders, we are only using the code G31.84 as instructed on book. To differentiate them, we added words after each of the code(such as "G31.84_Hungtington's disease").
> +1
3. we marked all the lines that we are going to delete as gray and notes as red (we don't know whether we should get rid of notes since they are neither symptom or evidence).
> Let's mark notes for removal. Provided we committing to data to github regularly, we can always roll back if we need to. However, for now I think it makes the most sense to eliminate them.
Anyway, weekend is coming!!!!!!


## 06/01/2017
I have completed most of the rows today and also added so many roles. Tomorrow Lucy(Thanks Lucy for helping me) and I will work on "Major and Mild Neurocognitive Disorders" in chapter 17. Rather than adding rows at the end of the document, we are going to create a new table first and add to the original one after we have finished it in the new one. 
> RJC: This is a very good idea, it will help minimize the possibility that we accidentally overwrite someone else's work! +1

After that, all of us will begin to check each others' work. 

Fun thing today: we went to the design thinking initiative today and got the chance to see so many cool things. 
> RJC: I'm glad you enjoyed it! We are working on scheduling a workshop in the next few weeks where those of you that are interested can go get trained on the equipment and then build something
## 05/31/2017
Today I finished 200 lines in DSM_symptom file. There are a few problems we solved. For example, Diagnosis with same symptom but different severity(also same code) are separated into different codes. However, this only happend when number of symptoms required for different severity levels are different. 
We also determined to change the code of certain diagnosis that have same code but different symptoms. The one I changed is the code for Phencyclidine Intoxication and Other Hallucinogen Intoxication. I added word description after their codes. 

## 05/30/2017
Last week we have worked on duration and age of onset for every diagnosis. However, we have found out that things are more complicated than we thought. Sometimes, there are duration specified for certain symptoms, and the criteria for different ages is also vague. 
Goal of this week:
1. collect information for duration and age of onset for every evidence required for every symptom and duration and age of onset for every symptom. (The last 350 rows in DSM_SYMPTOM file)
2. standardizing definition for vague vocabularies used in DSM. 
3. adding negative values for symptom that should not appear for certain diagnosis