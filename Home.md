# Felicia Walcott Capstone Project Google Analytics


This is an [R Markdown](http://rmarkdown.rstudio.com) Notebook. When you execute code within the notebook, the results appear beneath the code. 

Try executing this chunk by clicking the *Run* button within the chunk or by placing your cursor inside it and pressing *Ctrl+Shift+Enter*. 



Add a new chunk by clicking the *Insert Chunk* button on the toolbar or by pressing *Ctrl+Alt+I*.

When you save the notebook, an HTML file containing the code and output will be saved alongside it (click the *Preview* button or press *Ctrl+Shift+K* to preview the HTML file).

The preview shows you a rendered HTML copy of the contents of the editor. Consequently, unlike *Knit*, *Preview* does not run any R code chunks. Instead, the output of the chunk when it was last run in the editor is displayed.

You can find the dataset [HERE](https://www.kaggle.com/datasets/arashnic/fitbit)

```
# Install packages needed 

install.packages("tidyverse") 
install.packages("here") 
install.packages("skimr") 
install.packages("janitor") 
install.packages("dplyr") 
install.packages("sqldf") 
```
```
# Load libraries needed 
 
 library(tidyverse) 
 library(here)
 library(skimr) 
 library(janitor) 
 library(dplyr) 
 library(sqldf)
```
```
# Load datasets  

dailyIntensities_merged <- read.csv("dailyIntensities_merged.csv") 
dailyActivity_merged <- read.csv("dailyActivity_merged.csv")
dailyCalories_merged <- read.csv("dailyCalories_merged.csv")
dailySteps_merged <- read.csv("dailySteps_merged")
hourlyCalories_merged <- read.csv("hourlyCalories_merged.csv")
sleepDay_merged <-  read.csv("sleepDay_merged")
hourlyCalories_merged <- read.csv("hourlyCalories_merged")
```

```
# Convert Datasets into data frames and view them 
 
 dailyActivity <- data.frame(dailyActivity_merged) 
 glimpse(dailyActivity) 

 dailyCalories <- data.frame(dailyCalories_merged) 
 glimpse(dailyCalories) 

 dailyIntensities <- data.frame(dailyIntensities_merged)
 glimpse(dailyIntensities) 

 dailySteps <- data.frame(dailySteps_merged)
 glimpse(dailySteps)

 sleepDay <- data.frame(sleepDay_merged)
 glimpse(sleepDay)
```

``` 
#Remove Empty Rows or Columns 

remove_empty(dailyActivity), 
remove_empty(dailyCalories) 
remove_empty(dailyIntensities) 
remove_empty(dailySteps) 
remove_empty(sleepDay) 
``` 
```
#Check for N/A's 

sum(is.na(dailyActivity))
[1] 0

sum(is.na(dailyCalories))
[1] 0

sum(is.na(dailyIntensities))
[1] 0

sum(is.na(dailySteps)) 
[1] 0

sum(is.na(sleepDay))
[1] 0
```
```
#Check for distinct IDs in data frames 

n_distinct(dailyActivity$Id)
[1] 33

n_distinct(dailyCalories$Id)
[1] 33

n_distinct(dailyIntensitiesn$Id)
[1] 33 

n_distinct(dailySteps$Id)
[1] 33

n_distinct(sleepDay$Id)
[1] 24
```

 
They are 33 distinct Id is dailyActivities, dailyCalories, dailyIntensities and dailySteps.   
They are 24 distinct Ids for sleepDay.  
We do not know the participants' sex, age, or height. An analysis of these factors cannot be done with this dataset.

``` 
#Check how many rows they are  
 
nrow(dailyActivity)
[1] 940

nrow(dailyCalories) 
[1] 940 

nrow(dailySteps)
[1] 940

nrow(sleepDay) 
[1] 413

nrow(dailyIntensities)
[1] 940
```

#Check Average for Daily Calories, Daily Steps, Daily Very Active Minutes, Daily Sedentary Time, and Daily Sleep Time for Participants of the Study  

```
#Average Calories Burned a Day  

mean(dailyActivity[,15]) 
1] 2303.61  

#Average Total Steps 

mean(dailyActivity[,3]) 
[1] 7637.911  
````
The average American walks 3,000 to 4,000 steps a day or roughly 1.5 to 2 miles. The average Bellabeat Customer is above average compared to the average American but still below the recommended 10,000 steps for weight loss. https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/10000-steps/art-20317391

```
#Average Very Active Minutes 

mean(dailyActivity[,11]) 
[1] 21.16489 
21.16489 * 7 #Activity per week in minutes
[1] 148.1542 
148.1542/60  #Activity per week per hour 
[1] 2.469237 
```

If you are an adult, aim for at least 150 to 300 minutes of moderate-intensity physical activity or 75 to 150 minutes of vigorous-intensity physical activity each week. On average, based on this dataset, Bellabeat customers meet this standard of an average of 148 very active minutes a week. 
https://www.forbes.com/sites/brucelee/2021/01/01/new-who-guidelines-on-how-much-exercise-you-should-get/?sh=326f5fd87ad6 

```
#Average Sedentary Time 

mean(dailyActivity[,14]) 
[1] 991.2106 #Daily Sedentary Time in Minutes
991.2106 / 60 
[1] 16.52018 #Daily Sedentary Time in Hours   
```

This looks very high. The average sedentary time in the US is 7.7 hours a day. I assume sleep time is also included. Suppose you add 16.52018 + 6.991122 = 23.5113, which is almost the entire day. If you subtract the numbers, you get 9.529058 which is more reasonable and in line with the average. www.ncbi.nlm.nih.gov/pmc/articles/PMC7700832/ To combat 10 hours a day, moderate-intensity aerobic activity or 75 minutes per week. On average, Bellabeat customers do this with an average of 148 minutes a week of vigorous activity. 

```
#Average Sleep Time 

mean(sleepDay[,4]) 
[1] 419.4673  #Average Sleep Time in Minutes 
419.4673 / 60 
[1] 6.991122  #Average Sleep Time in Hours 
```

The Sleep Foundation recommends that the average adult get 7 to 9 hours of sleep a night, the average Bellabeat user in this study averages on the recommended lower end at 7 hours. https://www.sleepfoundation.org/how-sleep-works/how-much-sleep-do-we-really-need

```
#Chart 1 Total Minutes Asleep Verses Time in Bed 
 
 ggplot(data = sleepDay, aes(x = TotalMinutesAsleep, y = TotalTimeInBed)) + 
   geom_point() + stat_smooth(method = lm) + 
   labs(title = "Total Minutes Asleep vs Time in Bed") 
```
![Total Minutes Asleep vs Time in Bed](https://github.com/fwalcott/R-Capstone-Project-Google-Analytics-/issues/1)

There is a positive correlation between Total Time spent Asleep and Time In Bed.

```
#Total Time in Bed - Time asleep   

mean(sleepDay[,5]) - mean(sleepDay[,4]) 
[1] 39.17191 
```
Studies show that restricting waking time in bed can improve overall sleep by creating the association between being in bed and sleeping. https://www.wellandgood.com/fall-wellness-products-ulta-beauty/ 

```
#Graph 2 Total Minutes Asleep vs. Sedentary Minutes 
   
   (data = jointdataset, aes (x = TotalMinutesAsleep, y = SedentaryMinutes)) +
     geom_point() + stat_smooth(method = lm)
   labs(title = "Total Minutes Asleep by Sedentary Minutes") 
```
![Total Minutes Asleep vs Sedentary Minutes](https://github.com/fwalcott/R-Capstone-Project-Google-Analytics-/issues/6)

There is a negative correlation between Sedentary Minutes and Total Minutes Asleep.  
```
#Chart 3 Very Active Minutes vs. Calories Burned

  ggplot(data = dailyActivity, aes (x = VeryActiveMinutes, y = Calories)) +
   geom_point() + stat_smooth(method = lm) +
   labs(title = "Very Active Minutes  by Calories Burned") 
```
![Very Active Minutes vs Calories Burned](https://github.com/fwalcott/R-Capstone-Project-Google-Analytics-/issues/2)   

There is a positive correlation between Very Active Minutes and Calories Burned. 
 
```
 #Chart 4 Total steps vs. Total Daily Calories

  ggplot(data = dailyActivity, aes(x = TotalSteps, y = Calories)) +
    geom_point() + stat_smooth(method = lm) +
   labs(title = "Total steps Taken by Calories")
```
![Total Steps vs Daily Calories](https://github.com/fwalcott/R-Capstone-Project-Google-Analytics-/issues/4)

There is a positive correlation between Total Steps and Daily Calories. 

```
#Chart 5 Very Active Minutes vs Sedentary Minutes
   
   ggplot(data = dailyActivity, aes (x = VeryActiveMinutes, y = SedentaryMinutes)) +
     geom_point() + stat_smooth(method = lm)
   labs(title = "Very Active by Sedentary Minutes")            
```
![Very Active Minutes vs Sedentary Minutes](https://github.com/fwalcott/R-Capstone-Project-Google-Analytics-/issues/1)
   
There is a negative correlation between Very Active and Sedentary Minutes. 

##Recommendations  

The Bellabeat app should notify its users when to go to sleep to help its users set a consistent bedtime. Constant rest can help adults get better overall sleep and the recommended 7-9 hours needed to maintain optimal health. The alert should be customized to accommodate users' different lifestyles and work schedules.

The Bellabeat app should message its users to get out of bed if they have been lying in bed for more than an hour without sleeping. This is because lying in bed should signal sleep to the brain. Restlessness can signify not getting enough exercise throughout the day, not having a set sleep schedule, or if it frequently happens, a sign of a sleep disorder. 

The Bellabeat app should have a notification when someone has been sitting too long. For example, if a user has been sitting for more than two hours, the app should give a message to stand up, do some stretches, walk around the room and go back to what the user was doing. However, even these simple actions can tremendously benefit over the long term. 

The Bellabeat app should have a reminder when to exercise based on user preference and availability. It should be at least 20 to 30 minutes a day, five days a week, of vigorous activity. If the user wants to commit to doing more days, that amount of time could be decreased to 15 to 20 minutes of vigorous exercise 7 days a week.
If they preferred vigorous exercise every other day, that would be 35 to 45 minutes of vital exercise every other day. Still, it should always add up to the upper end of 120 to 150 minutes a week to combat sedentary time.  

###Sources  

https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/10000-steps/art-20317391 
https://www.forbes.com/sites/brucelee/2021/01/01/new-who-guidelines-on-how-much-exercise-you-should-get/?sh=326f5fd87ad6 
www.ncbi.nlm.nih.gov/pmc/articles/PMC7700832/ 
https://www.sleepfoundation.org/how-sleep-works/how-much-sleep-do-we-really-need 
https://www.wellandgood.com/fall-wellness-products-ulta-beauty/ 
