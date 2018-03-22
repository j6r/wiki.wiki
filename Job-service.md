**This is a proposal**

# Introduction

The web site needs to perform these functions:
* create a job (after a user has uploaded a file)
* get a list of the user's jobs
* get all of the information for a specific job

This document describes a set of APIs, collectively referred to as JobService until we come up with a better name, that the web site can use to get the information it needs.

All input and output will be in JSON format.


# Architecture

JobService will be implemented as one or more [Lambda functions](https://aws.amazon.com/lambda/). Lambda frees us from the need to set up a server. A Lambda function consists of a class with a lambdaHelper method that acts as a main() method. The lambdaHelper method takes two parameters. The context parameter is an object with fields for various environment/job metadata. The input parameter is a user-defined object containing data passed to the lambda function, similar to the args parameter of main(). 

[Amazon API Gateway](https://aws.amazon.com/api-gatewa) provides an interface that maps URIs to lambda functions in a RESTlike manner. The web site will use these URLs to send and request data.

![](https://drive.google.com/thumbnail?id=14DoaZT5UHcjzip_ilb8PsWjoA-ms-jtK&sz=w580-h250)