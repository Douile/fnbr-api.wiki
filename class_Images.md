# Images
_Child of [APIRequest](/Douile/fnbr-api/wiki/class_APIRequest)_
## Constructor
```Images(key,search,type,limit)```
* ```key``` (string) - Your API key.
* ```search``` (string) - Search string
* ```type``` (string) - One of [VALID_IMAGE_TYPES](/Douile/fnbr-api/wiki/const_VALID_IMAGE_TYPES) refines search type
* ```limit``` (integer) - Amount of images to find between [VALID_IMAGE_LIMIT_MIN](/Douile/fnbr-api/wiki/const_VALID_LIMIT_MIN) and [VALID_IMAGE_LIMIT_MAX](/Douile/fnbr-api/wiki/const_VALID_LIMIT_MAX)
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