Welcome to the MentalHealth wiki!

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