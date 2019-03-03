# Utopia <br />
Gets you the right music based on your mood! <br />

Features:
1. Choose your mood and get matching songs
2. Search for any song
3. See recommended songs based on your history

## Napkin diagram
![Napkin diagram](https://github.com/airavata-courses/Team-Rocket/blob/Project-1/NapkinDiagram.PNG)

## Architecture diagram (Milestone 2)
![Arch_diag](https://github.com/airavata-courses/Team-Rocket/blob/Project-2/Architecture_milestone_2.png)

## Sequence Diagram
![Seq_diag](https://github.com/airavata-courses/Team-Rocket/blob/Project-2/SequenceDiagram.png)


## User Stories

Using this application as a user I should be able to:

• Listen to songs based on mood.<br />• Search for songs by name.<br />• Listen to recommended songs.<br />• View my history and profile.<br /><br /> 
### Future Enhancements:

• Context based recommendations<br />• Custom Playlists<br />• Social networking<br />• Write unit tests and include it in Jenkins pipeline

## Improvements from Project-1

• **API GATEWAY**<br />
Previously all API calls were made by UI, which increased the load on React front-end. To overcome this problem we created API gateway that handles and directs all REST calls from mircoservices. UI is now purely presentation layer of the app.

• **ZOOKEEPER**<br />
Service registration and discovery was implemented using Zookeeper. All services run on different virtual machines and they are registered with Zookeeper so that API Gateway can discover services dynamically without knowing their actual addresses before. If any service goes down, and is run on a different machine, the API Gateway will get their address from Zookeeper as it maintains a registry of services.

• **RabbitMQ**<br />
Messaging queue is implemented for sending emails to new accounts that are registered with Utopia.

• **JENKINS CI/CD**<br />
Whenever Project-2 branch receives a new commit, all services are deployed automatically on respective VMs(we have implemented Master-Worker configuration for Jenkins).

## Instructions for building
### Prerequisite: You need to have a Spotify account

This [job](http://149.165.170.7:8080/job/Job_ZK_Clean/) is the entry point for Jenkins pipeline. Building this job (Job_ZK_Clean) will restart Zookeeper and sequentially trigger all other jobs. <br />

A commit to Project-2 branch will trigger this job as well. Once all jobs are completed, you can proceed to access the app through the browser

The UI service is hosted at [this address](http://149.165.169.248:3000/). We recommend Chrome browser.<br />
**NOTE**: After initial log-in, there is a significant delay (3-4 mins) to fetch the first set of songs (either by search/clicking a mood tile) This is a known [issue](https://github.com/airavata-courses/Team-Rocket/issues/112)

## Challenges Faced

• **ZOOKEEPER SERVICE REGISTRATION**<br />
We faced issues while implementing service registration-creating nodes and understanding directory structure with z-nodes.

• **MASTER WORKER CONFIGURATION IN JENKINS**<br />
Jenkins Master was unable to authorize with Worker through SSH due to improper permissions in Worker machines. This was resolved by making Master and Worker users ars sudoers.

• **UNTIMELY SERVICE EXPIRY**<br />
Services were being killed automatically even when nohup was provided. As a fix, BUILD_ID=dontKillMe was added as prefix. This is a known issue [#113](https://github.com/airavata-courses/Team-Rocket/issues/113).

 

