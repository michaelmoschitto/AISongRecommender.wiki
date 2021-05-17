# Meeting 1 (4/27), @ 12 PM:
Scrum master: Brendan

### Agenda:
* finish up set up of Git Hub
* construct backlog of tasks as issues
* assign firsts tasks for sprint
* make sure everyone is clear on tasks and what needs to get done 

### Attendees:
Jonathan Wallach (Note Taker)

Brendan Corr 

Michael Moschitto

### Notes:
1. We've established that the optimal use for our prediction model will involve allowing a user to directly link to their personal Spotify
2. Created a backlog of ~30 issues 
3. Of these issues we have placed all set-up related tasks into the first sprint
4. To assign these tasks to different team members we have reviewed each members strengths/weaknesses. Jonathan and Michael are both Computer Science majors so they will be handling tasks related to research / set up of Spotify API. Brendan will be handing tasks that are related to initial data cleaning / graphing.
5. Brendan's tasks are reliant on the completion of tasks by Michael and Jonathan, which is important to be aware of for the sprint.
6. While discussing tasks related to storing data we've decided that we should not create an SQL database, but rather just keep our data in a CSV file
7. The GitHub link is now ready to be submitted and everyone is on the same page with tasks.



# Meeting 2 (5/4), @ 12 PM:
Scrum master: Brendan

### Agenda:
* check in on progress of everyone's tasks
* Identify any projected problems or changes original plan
* work on troubling tasks together
* make sure everyone is clear on what should be done by the end of the week


### Attendees:
Jonathan Wallach 

Brendan Corr 

Michael Moschitto (note taker)


### Notes
1. Mike was able to finish up the ground work for much of the data pulling and spotipy API
2. Everything looks set up on our git hub and everyone on the same page on pulling/pushing to git hub
3. Figure out how to work in the genre of the song since it is not readily available on spotipy
4. Jonathan took over task to figure that out while Mike and Brendan continue to work on visualizations and analysis of data
5. Next steps to finish up the data exploration and make sure data is all in correct format for modeling
6. If get that far, start to build model

# Meeting 3 (5/16) @ 5:30 PM

### Agenda: 
* Review current state of project
* Establish plan for moving forward


### Attendees:
Jonathan Wallach (Note Taker)

Brendan Corr 

Michael Moschitto

### Notes:
1. The spiderweb graphs for each mood looks as expected
2. Random Forest model predicted song moods with 74% accuracy 
3. Could be beneficial to collect feature importance values (shuffle each column, see effect)
4. Going to look into training a neural network to see if we can beat the accuracy of the random forest model
5. It may be too difficult to add a recommended playlist directly to a user's playlist, so we may just have to output the songs to our UI








