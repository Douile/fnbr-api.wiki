# APIResponse
_Response from all [APIRequests](/Douile/fnbr-api/wiki/class_APIRequest)_
## Constructor
```ApiResponse(response)```
* ```response``` (requests.response) - raw response from requests get request
## Variables
* ```headers``` (object/dict) - Response headers
* ```json``` (object/dict) - Response data
* ```status``` (integer) - Response status code
* ```type``` (string) - Type of response one of [NONE_TYPE](/Douile/fnbr-api/wiki/const_NONE_TYPE), [ERROR_TYPE](/Douile/fnbr-api/wiki/const_ERROR_TYPE), [STATS_TYPE](/Douile/fnbr-api/wiki/const_STATS_TYPE), [IMAGE_TYPE](/Douile/fnbr-api/wiki/const_IMAGE_TYPE) or [SHOP_TYPE](/Douile/fnbr-api/wiki/const_SHOP_TYPE)
* ```data``` ([ShopResponse](/Douile/fnbr-api/wiki/class_ShopResponse), [StatResponse](/Douile/fnbr-api/wiki/class_StatResponse) or [ImageResponse](/Douile/fnbr-api/wiki/class_ImageResponse)) - Formatted response data only set if ```type``` is [STATS_TYPE](/Douile/fnbr-api/wiki/const_STATS_TYPE), [IMAGE_TYPE](/Douile/fnbr-api/wiki/const_IMAGE_TYPE) or [SHOP_TYPE](/Douile/fnbr-api/wiki/const_SHOP_TYPE)
* ```error``` (string) - Response error only set if ```type``` is [ERROR_TYPE](/Douile/fnbr-api/wiki/const_ERROR_TYPE)