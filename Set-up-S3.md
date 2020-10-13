# Overview

S3 is used to store the "Contact Us" query entered by users of the Flask website. The website saves the query as a JSON file in S3. They can then be viewed inside S3 and manually acted upon.

S3 is a file storage solution so perfect for storing data like JSON files.

In order to use S3, we need to:
1. create a bucket to store the JSON files
2. ensure the Elastic Beanstalk environment has access to the bucket to write the JSON files
3. secure the bucket so only authorised users can read the JSON files

## Create a S3 bucket

## Grant access to the bucket

## Secure the bucket

