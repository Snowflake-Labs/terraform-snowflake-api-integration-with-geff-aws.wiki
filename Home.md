# GEFF Wiki
​
## Overview
​
Generic External Function Framework (GEFF) is an extensible framework that is meant to be used as a _generic remote service_ in implementing a Snowflake External Function (EF). The GEFF implementation we will cover is extensible and written in Python and deployed in an AWS Lambda.

EFs powered by GEFF, allow SnowSQL code to interact with arbitrary endpoints over arbitrary protocols securely, abstracting advanced deployment options like async EF (> 30 secs) invocation used to land data results in S3.

Creation of a Snowflake EF/External Table (ET) breaks down into three parts:
Creating the cloud infrastructure resources
Creating the Snowflake Account level objects (API and Storage Integrations)
Creating the Snowflake DB level objects (EF, ET, Stage, Pipe, etc.)

​<br />
Creating an External Function (EF) is an involved process which requires jumping back and forth between AWS and Snowflake consoles, and using async invocation is a relatively advanced concept that can be abstracted from end users. This project aims to simplify this process by implementing a Terraform module that creates the following resources across the two providers as shown below:
​
| Resource            | Provider  |
| ------------------- | --------- |
| IAM Roles           | AWS       |
| API Gateway         | AWS       |
| S3 Bucket           | AWS       |
| Storage Integration | Snowflake |
| API Integration     | Snowflake |

It additionally provides a generic lambda that allows us to expose a generic external function that works for common ETLs using Snowflake.
​
## Drivers
​
The generic lambda function is divided into multiple endpoints supported by following driver:
​
### https
​
This is the driver that resolves most of the common ETL requirements as most 3party services expose their data via HTTP over TLS via REST APIs.
​
We invoke the external function with the following optional parameters:
| EF Headers | Python Data types | Description |
| ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `base-url` | `str` | is prepended to url unless it already starts with base-url |
| `url` | `str` | is appended to base-url, unless it already starts with base-url |
| `method` | `str` | GET, POST are support methods at this time. |
| `headers` | `str` / Dict | The following custom headers are supported by the lambda at this time and represent the corresponding values as mentioned below: 1. Header 1 <br> 2. Header 2 |
| `kwargs` | `str` / Dict | Represents any additional keyword arguments to be passed to |
| `auth` | `str` / Dict/ None | pinned authentication headers, e.g. {"host": "good.com", "bearer": "hunter2"} can be KMS ciphertext or Secrets Manager ARN to avoid Snowflake being able to retrieve secret or send anywhere other than pinned host |
| `params` | `str` / Dict | query parameters passed to the |
| `verbose` | `bool` | default to false, if set to true, returns {"headers": {...}, "body": ...} in lieu of just the body |
| `cursor` | `str` | OpenAPI standard cursor and parameter it should be assigned to in order to load the next page |
| `results-path` | `str` | if present, used to extract the results from a sub-path in the response. along with "cursor" or pagination headers, this allows for construction of results by iterating over multi-page responses |

Here’s an example invocation of the GEFF _https driver_:
​
```sql
CREATE SECURE EXTERNAL FUNCTION okta_api_connection(path STRING, params STRING)
RETURNS VARIANT
RETURNS NULL ON NULL INPUT
VOLATILE
MAX_BATCH_ROWS=1
COMMENT='okta_api_connection: (path STRING) -> response'
API_INTEGRATION=example_api_integration
HEADERS=(
  'base-url'='https://api.okta.com'
  'url'='{0}'
  'params'='{1}'
  'auth'='{"host":"api.okta.com","authorization":"SSWS dummy-token"}'
)
AS 'https://random-id.execute-api.dummy-region-1.amazonaws.com/prod-stage/https';
```
​
### XML RPC
​
| EF Headers    | Python Data types | Description                                                                           |
| ------------- | ----------------- | ------------------------------------------------------------------------------------- |
| `url`         | `str`             | Represents the base url for the API or service without additional REST endpoint paths |
| `method_name` | `str`             | The method that we want to call from the rpc client for the given URL.                |
| `kwargs`      | `dict`            | Dictionary unpacked into keyword arguments using \*\* operator.                       |


Example usage of the _xml rpc driver_:
​
```sql
CREATE SECURE EXTERNAL FUNCTION pypi_list_packages()
 RETURNS VARIANT
 RETURNS NULL ON NULL INPUT
 VOLATILE
 COMMENT='https://warehouse.pypa.io/api-reference/xml-rpc.html'
 API_INTEGRATION=SEC_SNOWALERT_API_INTEGRATION
 HEADERS=(
   'url'         = 'https://pypi.org/pypi'
   'method-name' = 'list_packages'
 )
 AS 'https://random-id.execute-api.aws-region.amazonaws.com/prod/xml_rpc';
```
​
### boto3
​
| EF Headers    | Python Data Types | Description                                                 |
| ------------- | ----------------- | ----------------------------------------------------------- |
| `client_name` | `str`             | Service which your going to use                             |
| `method_name` | `str`             | Requests to the service                                     |
| `region`      | `str`             | AWS region                                                  |
| `kwargs`      | `str`             | Represents any additional keyword arguments to be passed to |

Example of the boto3 driver:
​
```sql
CREATE SECURE EXTERNAL FUNCTION list_s3_objects()
 RETURNS VARIANT
 RETURNS NULL ON NULL INPUT
 VOLATILE
 COMMENT='https://warehouse.pypa.io/api-reference/xml-rpc.html'
 API_INTEGRATION=SEC_SNOWALERT_API_INTEGRATION
 HEADERS=(
    'client-name' = 's3'
    'method-name' = 'list_objects'
    'region'      = 'us-west-1'
    'Bucket'      = 'bucket-name'
 )
 AS 'https://random-id.execute-api.aws-region.amazonaws.com/prod/boto3';
```
​
### smtp
​
| EF Headers        | Python Data Types | Description                                 |
| ----------------- | ----------------- | ------------------------------------------- |
| `user`            | `str`             | username for authentication                 |
| `password`        | `str`             | password for authentication                 |
| `recipient_email` | `str`             | recipient email addresses                   |
| `text`            | `str`             | message body                                |
| `sender_email`    | `str`             | sender email address                        |
| `html`            | `str`             | html messege body                           |
| `subject`         | `str`             | email subject                               |
| `reply_to`        | `str`             | reply to email address                      |
| `cc`              | `str`             | cc email addresses                          |
| `bcc`             | `str`             | bcc email addresses                         |
| `host`            | `str`             | host name, default is set to smpt.gmail.com |
| `port`            | `str`             | port number, default is set to 587          |
| `use_ssl`         | `bool`            | default is set to True                      |
| `use_tls`         | `bool`            | default is set to True                      |

Example usage of the _smtp driver_:
​
```sql
CREATE SECURE EXTERNAL FUNCTION send_mail()
 RETURNS VARIANT
 RETURNS NULL ON NULL INPUT
 VOLATILE
 API_INTEGRATION = API_INTEGRATION_NAME
 HEADERS=(
  'user'='xxxx'
  'password'='xxxx'
  'sender_email'= 'user@gmail.com'
  'recipient_email'='someone_else@gmail.com'
  'text'='This is an example message'
 AS 'https://random-id.execute-api.aws-region.amazonaws.com/prod/smtp';
```
​
### google api client
​
| EF Headers             | Python Data Types | Description                    |
| ---------------------- | ----------------- | ------------------------------ |
| `service_name`         | `str`             | Name of services               |
| `service_version`      | `str`             | Version of service             |
| `resource_name`        | `str`             |                                |
| `method`               | `str`             | used get method                |
| `params`               | `str`             | query parameters passed        |
| `service_account_info` | `str`             |                                |
| `without_subject`      | `bool`            |                                |
| `scopes`               | `str`             |                                |
| `subject`              | `str`             |                                |
| `authorized_user_info` | `str`             | user Authorisation Information |

Example usage of the _google api client driver_:
```sql
CREATE SECURE EXTERNAL FUNCTION get_doc()
 RETURNS VARIANT
 RETURNS NULL ON NULL INPUT
 VOLATILE
 API_INTEGRATION = API_INTEGRATION_NAME
 HEADERS=(
  'service_name'            ='docs'
  'service_version'         ='v1'
  'authorized_user_info'    = 'xxxx'
  'resource_name'           ='document_name'
  'method'                  ='get'
AS 'https://random-id.execute-api.aws-region.amazonaws.com/prod/google';
```
​
### cloudwatch
​
| EF Headers   | Python Data Types | Description                                           |
| ------------ | ----------------- | ----------------------------------------------------- |
| `namespace`  | `str`             | Metrics group name                                    |
| `name`       | `str`             | Metric name                                           |
| `dimensions` | `str`             | various dimension combinations within each namespace. |
| `value`      | `str`             | value                                                 |
| `unit`       | `str`             | unit                                                  |
| `timestamp`  | `str`             | timestamp                                             |
| `region`     | `str`             | AWS region                                            |


Example usage of the _cloudwatch driver_:
```sql
CREATE SECURE EXTERNAL FUNCTION CPUUtilization()
 RETURNS VARIANT
 RETURNS NULL ON NULL INPUT
 VOLATILE
 API_INTEGRATION = API_INTEGRATION_NAME
 HEADERS=(
  'name_space'   ='AWS/EC2'
  'dimensions'   ='{
    "Name": "InstanceId",
    "Value": "i-1234567890abcdef0"
  }'
  'name'         = 'CPUUtilization'
AS 'https://random-id.execute-api.aws-region.amazonaws.com/prod/cloudwatch_metric';
```
​
### destination s3
​
| EF Headers    | Python Data Types | Description                |
| ------------- | ----------------- | -------------------------- |
| `destination` | `str`             | s3 bucket id               |
| `batch_id`    | `str`             | Any specific bucket object |
| `content`     | `str`             | Description of bucket      |

Example usage of the _destination s3 driver_:
​
```sql
CREATE SECURE EXTERNAL FUNCTION pypi_list_packages()
 RETURNS VARIANT
 RETURNS NULL ON NULL INPUT
 VOLATILE
 API_INTEGRATION = API_INTEGRATION_NAME
 HEADERS=(
  'destination'   =   's3://bucket_name'
  'batch_id'      =   'xxx'
  'content'       =  'This is an example'
AS 'https://random-id.execute-api.aws-region.amazonaws.com/prod/destination_s3
';
```
