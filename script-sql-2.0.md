/*
Navicat MySQL Data Transfer

Source Server         : tttt
Source Server Version : 50719
Source Host           : localhost:3306
Source Database       : xpath

Target Server Type    : MYSQL
Target Server Version : 50719
File Encoding         : 65001

Date: 2017-09-28 10:18:06
*/

SET FOREIGN_KEY_CHECKS=0;

-- ----------------------------
-- Table structure for url
-- ----------------------------
DROP TABLE IF EXISTS `url`;
CREATE TABLE `url` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `url` varchar(255) NOT NULL,
  `date` datetime DEFAULT NULL,
  `html` mediumblob,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=36 DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for xpath
-- ----------------------------
DROP TABLE IF EXISTS `xpath`;
CREATE TABLE `xpath` (
  `id_url` int(11) NOT NULL,
  `xpath` varchar(255) NOT NULL,
  `uidisplay` varchar(255) DEFAULT NULL,
  `elementid` varchar(50) DEFAULT NULL,
  `elementname` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`id_url`,`xpath`),
  CONSTRAINT `xpath_ibfk_1` FOREIGN KEY (`id_url`) REFERENCES `url` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
