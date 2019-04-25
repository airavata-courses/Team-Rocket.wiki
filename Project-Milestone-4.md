# Milestone 4

## Deliverables
* Multi-cloud deployment at TACC and IU Jetstream instances
* Blue green deployment
* OpenID Connect Login <br />
<br />

## Architecture Diagram<br />
![](https://github.com/airavata-courses/Team-Rocket/blob/Project-4-Blue/Architecture_milestone_4.png)
## Multi-cloud deployment <br />
Used HAProxy to act as intermediary between TACC and IU. <br />
We deployed only 1 HAProxy (IU cloud), which load balances across TACC instances as well <br />
To check the health of nodes, please visit the HAProxy dashboard below:
### HAProxy dashboard URL 
[http://149.165.170.244:32700](http://149.165.170.244:32700)
<br />
Username: someuser<br />
Password: password <br />

Kubernetes has been deployed on IU and TACC cloud instances.
### Kubernetes dashboard URLs
[TACC](https://129.114.16.64:31047) <br />
[IU](https://149.165.171.8:30291) <br />
Contact us for login token <br />

## Jenkins dashboard
[http://149.165.170.7:8080](http://149.165.170.7:8080) <br />
Contact us for credentials <br /><br />
_Jobs of importance:_ <br />
kubernetes_deployment <br />
kubernetes_deployment_blue <br /> <br />

## Steps to test this milestone
### Website should be accessed from the below URL only
[js-170-244.jetstream-cloud.org](http://js-170-244.jetstream-cloud.org)
<br />
### OpenID Connect
* Click on login at top right corner
* Click on the "Login with Google" button 
* Provide valid Google credentials to be redirected <br />
Note: Since a Spotify account is required to access the app, you would be presented with a Spotify login afterwards (one-time only) <br />
Note: Spotify login is required in order to fetch Spotify token for the API calls <br />

### Blue-Green Deployment Strategy
* There are two branches for blue green deployment
   1. Project-4-Blue: This branch will have latest code and will deploy on TACC jet stream whenever there is a commit.
   2. Project-4: This branch will deploy code on IU jet stream whenever there is commit.
* All task branches will be merged to Project-4-Blue branch whenever there is a pull request and it will update the TACC jet stream instances through Jenkins job. Hence this will be blue instance now.
* Project-4-Blue branch will be merged to Project-4 through pull request and it will update the IU jet stream instances through Jenkins job (_kubernetes_deployment_). When this step is done, both the jet stream instances will be at the same code level. <br />

### Testing Blue-Green Deployment:
* Do a dummy commit to Project-4-Blue branch
* Jenkins Job (kubernetes_deployment_blue) will be triggered and TACC jet stream instance will be updated
* Access the app and keep refreshing the browser till the change is visible, because the HAProxy can redirect you to any one of the instances, TACC (new version) or IU (old version),  in a round robin fashion.
* This way you can see the blue version and green version of the application

## Design choices made
* Used only 1 HAProxy in IU cloud (outside the Kubernetes cluster) as the load balancer between both TACC and IU instances
* Had to do this because Spotify needs to know only one redirect URL, after successful sign-in, to validate the app
* If we had kept 2 HAProxy instances, we wouldn't know which instance the request went to as HAProxy internally load balances between all registered nodes. Hence identifying the right redirect URL (IU one or TACC one) would not be possible.

## Attempts at load balancing
* We tried running 2 HAProxy instances (in TACC and IU). However, since we did not have an external DNS proxy to redirect client requests (and also due to the Spotify redirect issue mentioned above), decided not to explore further <br />

## Drawbacks
* Since only 1 HAProxy is available (at IU JetStream), it becomes a single point of failure


