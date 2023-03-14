# Table of content
- [General information](#general-information)
- [Best practices](#best-practices)
- [Continious integration or build](#continious-integration-or-build)
    - [Git branching strategies](#git-branching-strategies)
        - [GitFlow GitHubFlow](#gitflow-githubflow)
        - [Trunk-based strtegy](#trunk-based-strtegy)
        - [Git useful aspects](#git-useful-aspects)
    - [Pre-comits, liters, code formaters](#pre-comits-liters-code-formaters)
    - [Code analysing and testing ](#code-analysing-and-testing)
    - [Artifacts management](#artifacts-management)Best practices
- [Continious integration or build](#continious-integration-or-build)
- [Continious delivery/deployment or release](#continious-deliverydeployment-or-release)
- [Tools](#tools)
- [Tips & Tricks](#tips--tricks)  

# General information

CI/CD is splited to Continious integration, Continious delivery/deploymnet

# Best practices

https://faun.pub/best-practices-for-building-an-efficient-ci-cd-pipeline-142c515e6479  

# Continious integration or build

## Azure DevOps
### Licensing 
Basic:
- Access to all services offerings, except Test Plans
- First five users included for free

Basic + test Plans:
- The same as basic + test Management

Stakeholder:
- Work management
- No source control access
- Build and release pipelines
- No access to test offerings
- Read-only dashboard access

Other costs:
- Private projects:
    - 1 concurrent CI/CD hosted jobs with 1800 minutes per month
    - 1 concurrent CI/CD self-hosted job with unlimited minutes
    - 2GB of storage for Azure Artifacts
- Public projects:
    - 10 concurent CI/CD hosted jobs with unlimited minutes included
    - free access to boards, repositories and pipelines for anonymous users

### Disabling Unused Services
You can disable anused services in project settings: Project settings -> General -> Overview

### Azure DevOps organisations
Organisation can contain Team project and each can contain many teams.
Work items processes:
- Agile process
    - Epic -> Feature -> User Story/Bug -> Task  
- Scrum process
    - Epic -> Feature -> PBI/Bug -> Task
- CMMI process
    - Epic -> Feature -> Requirements/Bugs -> Task
- Basic process
    - Epic -> issues -> Task

### Azure Boards
Work Items 
They are like sticky notes on the board
Epics and Features are used in Product Backlog
User Stories/Bugs and Task are used in Sprints

Backlog
Can be enabled mapping to easly link Features to Epics

Boards 
To manage the progress of the Sprint
Configure the process in Settings -> Columns
Swimlines could be configuret for Production issues for example

Sprints
Move tasks between iterations

Area path and Iteration path for grouping.

Bugs
Can be enabled if they need

Work Item Queries
Generates a custom list of items


### Azure Repos
Types of source controle:
Centralized(TFVC)(decomissioned):
- all branches and changes are on the server
- you only have your own latest changes
Decentralized(Git):
- you have all branches and changes locally as well

Branching and merging strategies
3 strategies:
- GitHub Flow - feature branches from main and they merge back to main
- GitFlow - main, develop and releases branches
- Trunk based development - code is back to master several times a day and feature cannot be ready for user

Pull requests
You can add reviewers and task related to the PR.  

### Azure Pipelines
Build vs Release
Build creates artifacts.
Release deployes artifacts to target environment.

Agents Agent's pool
Pipeline -> Job -> Task
Task runs on Agent
Agent are grouped to Agent pools.
Agent pool can be defined in Job.
Aget pools are per project.
Self-hosted pool can be creted.

Creating Pipelines
Create a build stage

Create Service connections
It is Project Settings -> Pipelines -> Service connections

Create release
Add Artifact -> Add next stage

Libraries
Variable groups and secure files.

Task groups
You can group tasks from build stage to reuse them in different pipelines.

Deployment Groups

YAML Pipelines
2 types:
- Builds Only pipelien
- Multi stage pipeline

Stages -> Stage -> Jobs -> Job -> Tasks

Approve Stages in YAML Pipelines
From WebUI
Project settings -> Service Connections -> Enable New Service Connections Experience
After, there are approvals and checks in SC settings
It will Apply for the whole project's pipelines

From YAML
In Jobs change `job` to `deployment` and add `environment`
Add:
```
strategy:
  runOnce:
    deploy:
      steps:
      .....
```
In Enviroments choose your environment.
In Settings you can add Checks and Approvals

### Azure Test Plans

Test types:
- Unit tests
- Integration tests
- API tests
- Automated UI tests
- Manualy performed UI tests
- Exploratory testing

### Azure Artifacts
Feeds
Containers for one or more files
Packge feed can be Development, Pre-release and Release

Main types of feeds:
- NuGet
- NPM
- Maven
- Python
- Universal

Package can be promouted

Dashboards

Traceability

Extentions

## Git branching strategies

### GitFlow GitHubFlow

### Trunk-based strtegy

### Git useful aspects

Set up user  
```
git config user.email "app_svcgithubuser_p@marathonoil.com"
git config user.name "mro-SvcGitHubUser"
```  

Reference tags to commits
```
git tag -f v1 HEAD/<commit>/<branch>
git push origin v1 -f
```
## Pre-comits, liters, code formaters

## Code analysing and testing 

### GitHub CodeQL

### SonarCube

### Pytest

## Artifacts management

### GitHub packages

The preferable way to save artifacts are GitHub packages.  
Official [page](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages)  

### Nexus

Official [page](https://www.ibm.com/garage/method/practices/deliver/tool_nexus/)  

It is a good artifactory to save packages like pypi, jar

# Continious delivery/deployment or release

## Versioning, release, change management log

### Semantic release

To automate release and change log management there is very good solution Semantic release [github](https://github.com/semantic-release/semantic-release)  

## Different environments

It is preferable to have several environments:
DEV - code readianes checks, innovation testing, developers sandbox, etc.
TEST - quality asurance environment for performing integration, UAT, performance and other tests.
PROD - the production environment, where the application is deployed after passing all previous stagies.

## Deployment strategies

### At-once update 

The application is redeployed instead of existing one.
Advantages:  
- cheap from infrastructure perspective;  
- easy to implement;  
Disadvantages:  
- Service downtime window;  
- Takes time to recover if deployment unsuccessful;  

### Rolling update

The default way to deploy applications on ubernetes. Aplication is deployed instance by instance.  \

Advantages:  
- No downtime window;
- Each instance can pass livenes/readiness check before it is considered as ready;
- Can be ensured minimum number of working instances;
Disadvantages:  
- The roll back can tike time;
- The error in passing check can broke down the service;
- The implementation needs some expertise of engineers;  

### Canary update 

The deployment strategy, when only part of user are shitched to the new version of applications at time.  
For example, the users can migrate 10% per day to the new version till it reach 100% and the old version can be  
decomissioned.  

Advantages:  
- No downtime;
- The application readiness can be tested on small group of user first;
- Easy to revert previos version;

Disadvantages:
- Additional costs of infrature;
- Deployment and roll-back takes time;  

### Blue/Greem(Black/Red) deployment

The most popular deploymnet strategy for enterprise is Blue/Green.  
In this case each release is created a green environment, what is a clone of existing  
PROD environment with new version of application installed.  
The migration is happening by switching users from Blue to Green.  

Advantages:
- No downtime;
- Quick deployment and roll-back;

Disadvantages:
- Cost of infrastructure;
- More complex architecture;  

# Tools

## GitHub actions

To manage many workflow use `concurency`
To manage access from workflow use `permissions`
To avoide duplication of code use `reusable workflows`

## Jenkins

# Tips & Tricks