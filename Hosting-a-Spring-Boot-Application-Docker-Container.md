# Overview

This page aims to explore different options for hosting our FryRank application docker container. Since the primary focus of this project is not on dev-ops and we don't have a large dev team, resources and consideration should be made based on how much time and effort a solution is expected to take. Solutions that require less tooling to be built around the deployment and hosting process are preferable.

# Options

### IaaS vs PaaS

Infrastructure as a Service (IaaS) is a subtype of cloud computing where a provider provides computing resources (servers, storage, networking) over the cloud. This only extends as far as computing resources however, and while giving a large degree of freedom to the developer (such as load balancers, caching, and logging) requires developers to develop these tools themselves.

Platform as a Service (PaaS) goes a step further and provides a development and deployment environment on top of the cloud computing resources. This effectively allows a developer to get something up and running quicker because dev-ops software and deployments are already handled by the PaaS.

Based on our use case, we highly prefer PaaS solutions because of how little effort compared to IaaS we need to output to get a MVP. For now, the goal of the project is to get something up and running and the majority of the dev work should be focused on the FryRank application itself instead of building tooling and CI/CD pipelines.

## Self-hosted

This is one of the first options we explored. Ultimately we were able to get the docker container hosted on a server to some degree, but we found over multiple sessions that we were running into miscellaneous issues that mostly centered around the server being unable to contact certain resources out of its immediate network and having issues with its VPN from time to time. While this is eventually solvable, it's probably not in our best interests to invest a lot of time and resources into figuring out the root causes since they probably deal more with system configuration issues more than issues with the FryRank application itself. Because of this, we have opted to shelve this option in favor for one with less configuration and setup time. It's possible to revisit this one day when we have a MVP up and running.

Additionally, this comes with none of the benefits of cloud computing (but also none of the costs) 

## AWS Elastic Beanstalk

Elastic Beanstalk is a PaaS solution provided by AWS that sits on top of AWS EC (IaaS). Elastic Beanstalk offers integration with other AWS services and many knobs to tweak for areas within PaaS.

Elastic Beanstalk is free, but you must pay for the resources it utilizes such as EC2 instances. Those are not free and carry a complex pricing model that is detailed [here](https://aws.amazon.com/ec2/pricing/on-demand/).

## Heroku

Heroku is another PaaS with an easy-to-understand UI. It does not have a lot of customization compared to other PaaS but has the benefit of being very easy to use and get something running.

## Heroku vs Elastic Beanstalk

We're choosing to go with Heroku for the following reasons:
* Very quick and simple to deploy (even though it has less customization than AWS)
* Cost is relatively low
* Integration with MonogoDB and Spring Boot

# Issues with hosting and potential solutions

Ultimately, we decided to go with Heroku for hosting the backend and potentially the front end. While Heroku works great for hosting the backend, it is not in its normal flow to host both a frontend react and backend spring boot application in one repo and build and deploy both.

## Solutions
1. Try to utilize maven resource plugin to help add the react frontend resources into the output artifact. This is the solution I understand the least and utilizes a somewhat obscure plugin (and has no replies or any empirical evidence that it worked). ([Source](https://stackoverflow.com/questions/69901310/deploying-spring-app-with-react-frontend-to-heroku))
2. Split the react frontend and the spring boot backend into separate repos and build/host them separately. We'd probably want to find a new host for the frontend since heroku does not natively support hosting frontend applications that well. There might exist some buildpacks for react.js, but they would be from 3rd party git repos and would probably be dependent on those repos being maintained. A benefit to this would be a clear separation between client/server. A downside to this would be being dependent on potentially 2 separate resources to keep the app running. ([source](https://www.reddit.com/r/Heroku/comments/k2jnu0/deploying_node_js_react_js_application_to_heroku/))
3. 


