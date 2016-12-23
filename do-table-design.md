# table list
* habit

# detail

## habit

### Definition：

field | type | default | state
---|---|---|---
hid | bigint |  NO | habit id
name | varchar |  NO | habit name
type | tinyint |  NO | habit type
brief | varchar |  NO | habit brief
begin_time | int |  NO | habit keep time begin
endin_time | int |  NO | habit keep time begin
uid | int |  NO | user id

### Creat statement:
```
DROP TABLE IF EXISTS `habit`;
CREATE TABLE `habit` (
  `id` bigint(20) DEFAULT NULL,
  `name` varchar(255) DEFAULT NULL,
  `type` tinyint(4) DEFAULT NULL,
  `begin_time` int(11) DEFAULT NULL,
  `end_time` int(11) DEFAULT NULL,
  `uid` bigint(20) DEFAULT NULL,
  `brief` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```