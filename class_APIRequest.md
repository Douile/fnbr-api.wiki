# APIRequest
_Parent class for all API Requests_
## Constructor
```ApiRequest(key,endpoint,arguments)```
* ```key``` (string) - Your API key.
* ```endpoint``` (string) - The endpoint to connect to
* ```arguments``` (object/dict) - Object containing all additional queries
## Variables
* ```key``` (string) - API key set
* ```endpoint``` (string) - endpoint
* ```arguments``` (object/dict) - arguments
* ```response``` ([APIResponse](/Douile/fnbr-api/wiki/class_APIResponse)) - Response from ```self.send()``` only set after send has been called
---
## Functions
### url
```url()```
#### returns
```url``` (string) - The url for this request

---
### parseArguments
```parseArguments()```
#### returns
```args``` (string) - String of arguments for use in url

---
### send
```send()```
Sends the api request
#### returns 
```response``` ([APIResponse](/Douile/fnbr-api/wiki/class_APIResponse)) - response from the request