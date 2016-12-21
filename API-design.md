
# API list
* Log in
* Add habbit
* Coach link
* Coach report
* Top-up margin
* Refund margin
* History list
* History item
* Cheer
* Share
* Resource upload

PS： Api is based on beego frame for a quick start.

## Status code

### HTTP repose define
field | type | must | state
---|---|---|---
errno | int | yes | errno code 
errmsg | string | yes | error message
data | JSON | no | Related to the specific interface

### Errno
code | state
---|---
10000 | success
10001 | parameter error


# API detail
## Log in

Weixin provide interface to get user info.



```

```


## Add habbit 
Add new bad habbit what you what break;

URL：https://hostname:port/api/v1/habbit
Request methold： POST

Request parameter：

name | type | default | state
---|---|---|---
habbit_name | string | N | habbit name
habbit_type | int | N | default habbit select 

Result：


```
{
    "errno":10000,
    "errmsg":"success",
    "data":{}
}
```

## Coach link
Link a friend to be coach
Weixin maybe provide interface.

URL：https://hostname:port/api/v1/coach/link
Request methold： POST
Request parameter： 

name | type | default | state
---|---|---|---

Result：


```
{
    "errno":10000,
    "errmsg":"success",
    "data":{}
}
```




## Coach report
Coach report interface
URL：https://hostname:port/api/v1/coach/report
Request methold： POST

Request parameter： 


name | type | default | state
---|---|---|---
date | unsigned int | N | occur time
times | unsigned int | N | occur times
message | string | N | detail message
pimg | string | N | the proof picture
pvdo | string | N | the proof video

Result：


```
{
    "errno":10000,
    "errmsg":"success",
    "data":{}
}
```

## Top-up margin
Weixin maybe provide interface.

URL：https://hostname:port/api/v1/margin/recharge

## Margin refund
Weixin maybe provide interface.

URL：https://hostname:port/api/v1/margin/refund

## History list
URL：https://hostname:port/api/v1/history/list

Request methold： GET

Request parameter： 

name | type | default | state
---|---|---|---
habbit_name | string | N | max 64 char length
offset | int | 0 | for multipage
limit | int | 20 | for multipage

Result：


```
{
    "errno":10000,
    "errmsg":"success",
    "data":{
        "list" : [
            {
                "name" : "",
                "type" : 0,
                "biref" : "",
                "img" : "",
            },
        ],
    }
}
```

## History item
URL：https://hostname:port/api/v1/history/list

Request methold： GET

Request parameter： 
name | type | default | state
---|---|---|---
habbit_id | string | N | max 64 char length
```
{
    "errno":10000,
    "errmsg":"success",
    "data":{
        "name" : "",
        "type" : 0,
        "biref" : "",
        "detail" : "",
        "blist" : [ // break list
            {
                "date" : 0,
                "times" : 1,
                "message" : "",
                "pimg" : "",
                "pvdo" : "",
            },
        ],
    },
}
```

## Cheer
URL：https://hostname:port/api/v1/usr/cheer

Request methold： POST

Request parameter： 
name | type | default | state
---|---|---|---
message | string | N | in 255 char

Result：


```
{
    "errno":10000,
    "errmsg":"success",
    "data":{
        "message" : '',
        "img_url": '',
    }
}
```


## Share
Weixin maybe provide interface.
URL:https://hostname:port/api/v1/usr/share

## Resource

URL:https://hostname:port/api/v1/resource/img



