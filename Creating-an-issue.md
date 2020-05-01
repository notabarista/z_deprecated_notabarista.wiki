# Creating an issue

## Introduction

This document contains the general guidelines on how to create an issue.

Two types of issues are defined:
* Task
* Bug.

### Steps to create a new issue
1. Click on the plus sign in the _Open_ board.

![step1](images/create_step1.PNG)

2. Write a title for the note and click _Add_.

![step2](images/create_step2.PNG)

3. Click on the three dots of the note and select _Convert to issue_.

![step3](images/create_step3.PNG)

4. Add description in the body - follow the guide lines.

![step4](images/create_step4.PNG)

5. Check if guidelines are respected.

### Guidelines for tasks

#### Title

A short description of the task.

#### Body

Should have the following sections:
* Description
* (OPTIONAL) Verification criteria 

Description:
* Describe the issue as clear as possible
* Attach useful resources(images, links, etc)
* (OPTIONAL) Set the ticket priority using one of the labels: _minor_, _major_, _critical_

Verification criteria: if needed to add additional information that can help to check the task functionality.
 
### Guidelines for bugs

#### Title

A short description of the task.

#### Body

Should have the following sections:
* Description
* (OPTIONAL) Verification criteria 

Description:
* Describe the steps to reproduce the issue
* Version of the app
* Additional details such as error/warning messages
* Attach useful resources(images, links, etc)
* Frequency 
* (OPTIONAL) Set the ticket priority using one of the labels: _minor_, _major_, _critical_ 

Verification criteria: use the label _bug_ to consider is bug issue.

**:warning: Before working on a bug issue, it requires to set a verification label: _not reproducible_, _inconsistent_, _reproducible_**

### Definition of Done

To consider that an issue is done, **all** acceptance criteria requires to be covered.

Bellow we have the acceptance criteria's that can be present in the issue description:
* All issues **must** be reviewed
* Code guidelines should be consistent - TBD
* Unit/Developer tests for core functionality
* (OPTIONAL) Static analysis code required
