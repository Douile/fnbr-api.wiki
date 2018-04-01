# Shop
_Child of [APIRequest](/Douile/fnbr-api/wiki/class_APIRequest)_
## Constructor
```Shop(key)```
* ```key``` (string) - Your API key.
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