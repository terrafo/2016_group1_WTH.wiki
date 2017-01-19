# Storm scenario
## Introduction
The inspiration for the SDSS which we are designing comes from real-time, real-world role-playing games. As with any game of this type, the user is encouraged to perform quests/tasks and training. However the push to perform in the case of our SDSS is not a will to progress in a story-line, but an urge to volunteer (Fernandez, Barbera and van Dorp, 2006). However, in disaster situations volunteering can actually be very problematic. As Fernandez et al.(2006) note, there are 3 issues that have to be handled:

1. Volunteer Response will occur regardless of a request for their assistance    
2. Matching volunteers to needs    
3. Volunteer Health and Safety Issues

With the SDSS that we will develop in the 10 following weeks, we will tackle these problems and also identify elements which are necessary to have a working application, focusing on incorporating all types of volunteers in the disaster relief process. 

##Stakeholders
As noted in the introduction, the end product will focus on a volunteer. However, the goal of it is to decrease the load of low-risk tasks on the emergency services, so the disaster relief process is sped up. With this in mind, we make a hypothesis that they will be interested in providing enough data and information to the application.

##Input
The data necessary for the application can be split into 3 categories:

1. Event (location, type, duration)
2. Volunteered resource (location, tool, skill, willingness)
3. Geographic information (maps and road networks)

The last element could not only be used for the visualization, but also for accessibility tracking. This could benefit the volunteer safety and health issue mentioned in the introduction, as it could navigate and avoid streets with events that are too dangerous to approach. This was not implemented in the final plugin release, but is a thing to consider if improvements were to take place. Moreover, having the information about the resources, we can further increase the success possibility of an event by matching volunteers to their needs and skill levels. Lastly, the event information is the most crucial part of the application if we are to ensure safety of the volunteered resources. However, in this case we assume that the information provided by the Dutch emergency services would evaluate the danger and urgency of the situation, whilst the Volunteered Geographic Information (VGI) of the new events would only report cases which are not life-threatening. In other words, any task would be safe to perform as long as the volunteer has the tools and the skills to do it.

##Output and goal
The output of this project should be a mobile application mock-up, based on a plugin made in GIS. The goal of the SDSS is, on the one side, to help manage the volunteered resources and, on the other, try to encourage users to volunteer by gamifying the process.
