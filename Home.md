## Introduction
### Background
This project aims to practice AWS serverless, a modern, mainstream and cloud native technology. It's based on N-tier architecture style:
* Frontend: HTML, Jquery autocomplete widget and Ajax
* Proxy layer: AWS Lambda, API Gateway
* Service layer: Springboot
* Persistency layer: Dynamodb

## Architecture
### Development view
**Development architecture diagram**
![development architecture diagram](https://github.com/dikers/serverless/blob/master/doc/picture/7.png?raw=true)

**Why serverless**

A brief lookback on cloud compute evolution

**Development architecture diagram**
<div align=center> 
<img src='https://github.com/aqiao/aws-serverless-demo/blob/main/resouces/aws-demo-serverless-evolution.png' alt='cloud compute evolution'/>
</div>
Reference: https://saasmetrics.co/iaas-paas-faas-saas-understanding-the-cloud-computing-pyramid/

**Strengths**

* Serverless management
* Scalable to extend
* Pay as you go
* Reduce maintenance effort
* Automatic high availability implementation

### Infrastructure view
From serverless architecture point of view, the infrastructure view is transparent for developers, it means dev can focus on business implementation more easily than ever before.
### DevOps view
Use AWS Amplify to setup a one-click release
### Security view
* SSL data transport
* Data encryption on S3 and dynamodb

## Implementation
### Create IAM user and git repo
The process is quite easy, only highlight some key steps here:

1 Install AWS Cli and set credential for local development
```
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```
2 Bind public key of git account to AWS IAM account
Upload public key to generate a SSH key ID
for this demo I created IAM account `developer` and `https://github.com/aqiao/aws-serverless-demo` repo. 
> Note: Please DO NOT expose access key and secret key on configuration file like `application.properties` or `application.yml`, or AWS will restrict your IAM account permission.

![credential](https://github.com/aqiao/aws-serverless-demo/blob/main/resouces/credentials.png)

After performing above two steps, I created `developer` as IAM account, and `https://github.com/aqiao/aws-serverless-demo` as git repo

### Frontend
AWS Amplify is a set of tools and services that can be used together or on their own, to help front-end web and mobile developers build scalable full stack applications, powered by AWS. With Amplify, you can configure app backends and connect your app in minutes, deploy static web apps in a few clicks, and easily manage app content outside the AWS console.

Amplify supports popular web frameworks including JavaScript, React, Angular, Vue, Next.js, and mobile platforms including Android, iOS, React Native, Ionic, Flutter. Get to market faster with AWS Amplify.

How it works
1. Create App
Open amplify console and create app, then select the web file source. In my case, i choose git repo

![amplify-1](https://github.com/aqiao/aws-serverless-demo/blob/main/resouces/amplify-1.png)

2. Connect git repo and branch
Specify git repo and branch

![amplify-2](https://github.com/aqiao/aws-serverless-demo/blob/main/resouces/amplify-2.png)

3. Specify the basepath to build (Optional)
Exclude the unnecessary files to accelerate build and deployment

![amplify-3](https://github.com/aqiao/aws-serverless-demo/blob/main/resouces/amplify-3.png)
4. Automatic deployment
Once you commit your code, Amplify will detect the changes and trigger deployment automatically
![amplify-4](https://github.com/aqiao/aws-serverless-demo/blob/main/resouces/amplify-4.png)

5. Case Show
Do some changes on index.html

### Proxy Layer
AWS Lambda



