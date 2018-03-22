**This is a proposal**

# Introduction

The web site (hereafter called "client") needs to perform these functions:
* [create a job](#create-a-job) (after a user has uploaded a file)
* [get a list](#list-jobs) of the user's jobs
* get all of the information for a specific job

This document describes a set of APIs, collectively referred to as JobService until we come up with a better name, that the client can use to get the information it needs.

All input and output will be in JSON format.


# Architecture

JobService will be implemented as one or more [Lambda functions](https://aws.amazon.com/lambda/). Lambda frees us from the need to set up a server. A Lambda function consists of a class with a lambdaHelper method that acts as a main() method. The lambdaHelper method takes two parameters. The context parameter is an object with fields for various environment/job metadata. The input parameter is a user-defined object containing data passed to the lambda function, similar to the args parameter of main(). 

[Amazon API Gateway](https://aws.amazon.com/api-gatewa) provides an interface that maps URIs to lambda functions in a RESTlike manner. The client will use these URLs to send and request data.


# APIs

## Create a job

The client will call this API to register that a user has uploaded a new note image and to request a decryption job to be performed. The API will return the new job's ID. The actual decryption job will run asynchronously. 

### Input data
* userid: the ID of the user who uploaded the file
* imageURI: the name and location of the image uploaded by the user (actual format TBD)

We may also be able to take the image data itself here and use this service to send the image to S3 instead of having the client make two calls.

### Output data
* jobID: the ID for the job (most likely the row ID from the database)

![](https://drive.google.com/thumbnail?id=14DoaZT5UHcjzip_ilb8PsWjoA-ms-jtK&sz=w580-h250)

### Example

URI: https://api.amazonaws.com/jobs/create

Message body:
```json
{
  "userid": "abc123",
  "imageURI": "https://s3.amazonaws.com"
}
```

API response:
```json
{
  "jobid": "19384292"
}
```

## List jobs

This API retrieves all jobs associated with a user. The main use case is for the client to display a table of the user's jobs with columns for ID, status, etc. 

### Input data

* userid: the user's ID (goes in the URL)

#### Output data

A list of jobs with the following attributes:

* jobid
* status
* createdDate


![](https://drive.google.com/thumbnail?id=19WhFMac5vqRZBCSgbR-RRPLw6HdnZMFg&sz=w580-h250)

### Example

TBD

## Get a job

### Input data

* job ID (in the URL)

### Output data

* 

![](https://drive.google.com/thumbnail?id=1NeQuJEUiE5J34QKThdzO-O6xUorpTFEg&sz=w580-h250)
