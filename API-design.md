
# API list
1.Log in;

2.Add new bad habbit what you what break;

3.Link a friend to be coach;

4.Coach report interface;

5.Top-up margin;

6.Application for refund;

7.History list;

8.History item;

9.Cheer for yourself;

10.share;

11.upload

Ps： Api is based on beego frame for quick start.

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

Use Weixin interface:

```

```


## Add new bad habbit what you what break;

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

## Link a friend to be coach
Weixin maybe provide interface.



## Coach report interface
URL：https://hostname:port/api/v1/report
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


## Application for refund
Weixin maybe provide interface.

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

## Cheer for yourself
URL：https://hostname:port/api/v1/cheer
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


## share
Weixin maybe provide interface.

## upload


