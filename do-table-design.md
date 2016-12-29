# table list
* habit

# detail

## 商户表merchant
### Definition：

field | type | default | state
---|---|---|---

### Creat statement:
```
-- ----------------------------
-- Table structure for v1_merchant
-- ----------------------------
DROP TABLE IF EXISTS `v1_merchant`;
CREATE TABLE `v3_merchant` (
  `merchant_id` char(40) NOT NULL,
  `merchant_merchant_id` int(11) NOT NULL DEFAULT '0' COMMENT '交易平台商户id',
  `merchant_name` varchar(255) NOT NULL DEFAULT '',
  `status` tinyint(1) unsigned NOT NULL DEFAULT '0',
  `add_time` int(11) unsigned NOT NULL DEFAULT '0',
  `update_time` int(11) unsigned NOT NULL DEFAULT '0',
  `bgimg` varchar(255) NOT NULL DEFAULT '',
  `tel_id` int(11) unsigned NOT NULL DEFAULT '0',
  `last_user` varchar(255) NOT NULL DEFAULT '',
  `erp_taxrate` int(11) NOT NULL DEFAULT '0' COMMENT '税率',
  `erp_merchant_taxrate` int(11) NOT NULL DEFAULT '0' COMMENT '扣点费率',
  `ext` mediumtext NOT NULL,
  PRIMARY KEY (`merchant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='商户表';
```



## 商品表product
### Definition：

field | type | default | state
---|---|---|---


### Creat statement:
```
-- ----------------------------
-- Table structure for v1_products
-- ----------------------------
DROP TABLE IF EXISTS `v1_products`;
CREATE TABLE `v3_products` (
  `product_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `product_name` varchar(255) NOT NULL DEFAULT '',
  `status` tinyint(1) unsigned NOT NULL DEFAULT '2',
  `update_time` int(11) unsigned NOT NULL DEFAULT '0',
  `add_time` int(11) unsigned NOT NULL DEFAULT '0',
  `spu_no` varchar(100) NOT NULL DEFAULT '0',
  `merchant_id` int(11) unsigned NOT NULL DEFAULT '0',
  `category_one_id` int(11) DEFAULT NULL COMMENT '当前商品所属一级分类',
  `category_id` int(11) unsigned NOT NULL DEFAULT '0',
  `product_type` tinyint(1) unsigned NOT NULL DEFAULT '1',
  `selling_num` int(11) unsigned NOT NULL DEFAULT '0',
  `ext` mediumtext NOT NULL,
  `kuchun` int(11) unsigned NOT NULL DEFAULT '0',
  `ishide` tinyint(1) NOT NULL DEFAULT '0' COMMENT '商品是否隐藏（0-不隐藏，1-隐藏）',
  PRIMARY KEY (`product_id`)
) ENGINE=InnoDB AUTO_INCREMENT=19707 DEFAULT CHARSET=utf8 COMMENT='商品表';
```


