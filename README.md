# EXPERIMENT 5: AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
# DEVELOPED BY: Preetha K
# REGISTER NUMBER: 212224100044

## 1. Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## 2. Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

## 3. Introduction

AWS CloudTrail is a monitoring and auditing service that records activities performed in an AWS account.

It helps identify:
- Who performed an activity.
- What operation was performed.
- When the activity occurred.
- Which AWS service was involved.
- The AWS Region where the activity occurred.
- Whether the operation generated an error.

CloudTrail Event History provides a view of recent management events for auditing and monitoring purposes.

## 4. Implementation Procedure

### PART A – ACCESS AWS CLOUDTRAIL

**Step 1: Login to AWS**

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for CloudTrail in the AWS search bar.
4. Select AWS CloudTrail.
5. Open the CloudTrail Dashboard.

**AWS CloudTrail Dashboard**

<img width="1888" height="917" alt="image" src="https://github.com/user-attachments/assets/7106e34c-89c4-426c-9270-38d1945812f1" />

### Step 2: Open Event History

1. In the CloudTrail navigation menu, select Event history.
2. View the recent AWS management events.
3. Examine the available event details.
4. Filter the events using the event name CreateBucket.

The Event History page displays:
- Event Name
- Event Time
- User Name
- Event Source
- Resource Type
- Resource Name

**CloudTrail Event History**

<img width="1891" height="988" alt="image" src="https://github.com/user-attachments/assets/b3a9a5cc-bc64-4e11-ac92-1f7bf924436c" />


### PART B – ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select CreateBucket Event

1. From Event History, select the CreateBucket event.
2. Open the event details.
3. Examine the event information.
4. Identify the user, event source, AWS Region, and operation status.

### Step 4: Analyze the CreateBucket Event

The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

**Observation Table 1: CreateBucket Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 08:22:52 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 (Mumbai) |
| Read-only | false |
| Error Code | - (No error reported) |
| Activity | S3 bucket creation |
| Resource Type | AWS::S3::Bucket |
| Resource Name | preetha |
| Result | Successful (no error reported) |

**CreateBucket Event Details**

<img width="1901" height="1032" alt="image" src="https://github.com/user-attachments/assets/83beb3db-792c-43ba-9da9-6cc94f9dcc9a" />


### PART C – IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event

1. Return to CloudTrail → Event History.
2. Select another available event.
3. Open its details.
4. Examine the event information.

The event selected for this experiment is AutomatedDefaultVpcCreation.

This event is associated with Amazon EC2.

### Step 6: Analyze the Second Event

**Observation Table 2: AutomatedDefaultVpcCreation Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 08:35:22 (UTC+05:30) |
| User Name | - (Not displayed) |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 (Mumbai) |
| Read-only | false |
| Error Code | - (No error reported) |
| Activity | Automated default VPC creation |
| Resource Type | No resources referenced |
| Result | No error reported |

**AutomatedDefaultVpcCreation Event Details**

<img width="1901" height="1047" alt="image" src="https://github.com/user-attachments/assets/8f71bfab-3ed5-4fa3-a60c-dc57baf3a17d" />


### PART D – COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison

The two CloudTrail events are compared based on their event time, user identity, event name, event source, AWS Region, read-only status, and result.

**Observation Table 3: Event Comparison**

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | October 31, 2026, 08:22:52 | October 31, 2026, 08:35:32 |
| User Name | root | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-south-1 | ap-south-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation | Automated VPC creation |
| Result | No error reported | No error reported |

## 5. SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When and Where

**Event 1 – CreateBucket**

- **WHO:** root
- **WHAT:** Created an Amazon S3 bucket.
- **WHEN:** October 31, 2026, 08:22:52 (UTC+05:30).
- **WHERE:** ap-south-1 (Mumbai).
- **RESULT:** No error code was reported.

**Event 2 – AutomatedDefaultVpcCreation**

- **WHO:** User name was not displayed in the event details.
- **WHAT:** Automated default VPC creation.
- **WHEN:** October 31, 2026, at 08:35:32 (UTC+05:30).
- **WHERE:** ap-south-1 (Mumbai).
- **RESULT:** No error code was reported.

### Step 9: Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| October 31, 2026, 08:22:52 | root | CreateBucket | Amazon S3 | ap-south-1 | false | No error | S3 bucket creation |
| October 31, 2026, at 08:35:32 | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | No error | Automated VPC creation |

## 6. Meaning of Important CloudTrail Fields

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred. |
| User Name | User or identity associated with the activity. |
| Event Name | AWS operation that was performed. |
| Event Source | AWS service that generated the event. |
| AWS Region | Region where the activity occurred. |
| Read-only | Indicates whether the event was only a read operation or involved a change. |
| Error Code | Indicates whether an error occurred. |

## 7. Results and Observations

1. AWS CloudTrail was accessed successfully through the AWS Management Console.
2. Event History was used to view recorded AWS management events.
3. The CreateBucket event was analyzed to identify an Amazon S3 bucket creation operation.
4. The AutomatedDefaultVpcCreation event was analyzed to identify an Amazon EC2-related activity.
5. Both events were recorded in the ap-south-1 (Mumbai) Region.
6. Both events displayed read-only as false.
7. No error code was reported for either event.
8. The two events were compared using their audit information.

