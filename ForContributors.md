# Create a token for Slack notification

In order to make test code work properly, please set Slack token to environment variable.

## Step1

https://api.slack.com/apps

1. Create New App
1. App Name
1. Development Slack Team
1. Create App

<img width="1245" alt="step1" src="https://user-images.githubusercontent.com/11032365/42421002-4bc4c63a-8309-11e8-9bc3-08c98d4fb26e.png">

## Step2

add permission scope.

![step2](https://user-images.githubusercontent.com/11032365/42421011-69ae72d6-8309-11e8-950e-6f1320083d40.png)

Please select `Send messages as YOUR_APP_NAME`

## Step3

Click `Save Changes`

![step3](https://user-images.githubusercontent.com/11032365/42421022-86902cbe-8309-11e8-8ec2-cddf5a2a5d07.png)

## Step4

Click `Install App To Team`

![step4](https://user-images.githubusercontent.com/11032365/42421042-da2c758a-8309-11e8-890c-66248c6e37e9.png)

![step4-1](https://user-images.githubusercontent.com/11032365/42421049-f5a18ce2-8309-11e8-97bf-72969c81745f.png)

## Step5

https://api.slack.com/apps

![step5-1](https://user-images.githubusercontent.com/11032365/42421060-2fcd88bc-830a-11e8-942c-140c1d7a35c0.png)

- Click `OAuth & Permissions`
- Copy `OAuth Access Token`

![step5-2](https://user-images.githubusercontent.com/11032365/42421061-34588fb2-830a-11e8-82cf-cfaaf899f38f.png)

## Step6

Set environment variable.

```
echo export AWS_LAMBDA_NODE_LOGGER_SLACK_TOKEN=YOUR_TOKEN >> ~/.bash_profile
echo export AWS_LAMBDA_NODE_LOGGER_SLACK_CHANNEL=YOUR_CHANNEL >> ~/.bash_profile
source ~/.bash_profile
```