## Updated Architecture Diagram
### Kubernetes Cluster
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-3/Kubernetes_cluster.png)
### System Architecture
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-3/Architecture_milestone_3.png)

## Tasks Accomplished<br>
• Dockerized individual services<br>
• Setup Kubernetes Master-worker for load balancing<br>
• Jenkins CI/CD for deployment of Docker Containers<br>
• News Feature- Sentiment analysis of news headlines to recommend new set of songs<br>
• Load testing using JMeter<br>

## Load Testing using JMeter<br>
The application was tested for capacity with 3 replicas for each service. All tests were performed by hitting endpoint '/profileservice/get_personal_details' through API Gateway.<br>
### 3 Replicas<br>
The test was run for 2000,5000,9000 requests. The failure point was observed to be approximately 6400 requests. <br>
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-3/JMeter/Summ-9000-3.png)<br>
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-3/JMeter/Graph-9000-3.png)<br>

### 5 Replicas<br>
The replicas were increased to 5 for each service and performance was improved. The failure point was approximately 8500 requests. <br>
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-3/JMeter/Summ-9000-5.png)<br>
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-3/JMeter/Graph-9000-5.png)<br>

For more detailed test results go [here](https://github.com/airavata-courses/Team-Rocket/tree/Project-3/JMeter)<br>

## Steps to test the application<br>
The app is running at : http://149.165.171.8:30007<br>
You can use the following credentials to try logging in:
Username: a@gmail.com
Password: 1234<br>

### Kubernetes<br>
Kubernetes cluster has 4 worker nodes.<br>
Fault tolerance can be tested through the [dashboard](https://149.165.171.8:30291)<br>
• Click on Pods from the side menu<br>
• Choose any running pod and click on the three dots icon to get the delete option<br>
• You can view the status of newly generated pod as well<br>

Contact us for login credentials.<br>

### Jenkins<br>
Git Webhook has been implemented and build is triggered on commit to 'Project-3' branch.<br>
The **kubernetes_deployment** job builds docker images for each service, pushes them to docker hub and runs the deployment yaml file. Also, patches are also applied for each service to enable rolling updates.<br>

Jenkins can be accessed [here](http://149.165.170.7:8080)<br>
Contact us for login credentials.<br>

## Challenges Faced
• Old Docker images were not being deleted and caused disk space issues

