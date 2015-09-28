存属个人娱乐，使用CI框架进行开发一个含有登陆，auth权限验证，后台管理员管理登陆的简单项目
1：数据库结构如下（使用mysql）
/*
 Navicat Premium Data Transfer

 Source Server         : mysql_localhot
 Source Server Type    : MySQL
 Source Server Version : 50624
 Source Host           : localhost
 Source Database       : codeigniter

 Target Server Type    : MySQL
 Target Server Version : 50624
 File Encoding         : utf-8

 Date: 09/28/2015 17:07:46 PM
*/

SET FOREIGN_KEY_CHECKS = 0;

-- ----------------------------
--  Table structure for `auth_group`
-- ----------------------------
DROP TABLE IF EXISTS `auth_group`;
CREATE TABLE `auth_group` (
  `id` mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
  `title` char(100) NOT NULL DEFAULT '',
  `status` tinyint(1) NOT NULL DEFAULT '1',
  `rules` varchar(256) NOT NULL DEFAULT '',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM AUTO_INCREMENT=44 DEFAULT CHARSET=utf8;

-- ----------------------------
--  Table structure for `auth_group_access`
-- ----------------------------
DROP TABLE IF EXISTS `auth_group_access`;
CREATE TABLE `auth_group_access` (
  `uid` mediumint(8) unsigned NOT NULL,
  `group_id` mediumint(8) unsigned NOT NULL,
  UNIQUE KEY `uid_group_id` (`uid`,`group_id`),
  KEY `uid` (`uid`),
  KEY `group_id` (`group_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- ----------------------------
--  Table structure for `auth_rule`
-- ----------------------------
DROP TABLE IF EXISTS `auth_rule`;
CREATE TABLE `auth_rule` (
  `id` mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
  `name` char(80) NOT NULL DEFAULT '',
  `title` varchar(255) NOT NULL DEFAULT '',
  `type` tinyint(1) NOT NULL DEFAULT '1',
  `status` tinyint(1) NOT NULL DEFAULT '1',
  `condition` char(100) NOT NULL DEFAULT '',
  `parent_id` mediumint(8) DEFAULT '0',
  `sort` mediumint(8) DEFAULT '1',
  `display` tinyint(1) NOT NULL DEFAULT '1' COMMENT '1:显示  0：不显示',
  `class` varchar(64) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`)
) ENGINE=MyISAM AUTO_INCREMENT=27 DEFAULT CHARSET=utf8;

-- ----------------------------
--  Table structure for `user`
-- ----------------------------
DROP TABLE IF EXISTS `user`;
CREATE TABLE `user` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(255) NOT NULL,
  `password` varchar(64) NOT NULL,
  `email` char(100) DEFAULT NULL,
  `mobile` char(15) DEFAULT NULL,
  `reg_ip` varchar(15) DEFAULT NULL,
  `reg_time` int(10) DEFAULT NULL,
  `last_login_time` int(10) DEFAULT NULL,
  `last_login_ip` varchar(15) DEFAULT NULL,
  `login_count` int(11) DEFAULT NULL,
  `update_time` int(10) DEFAULT NULL,
  `status` enum('1','0') DEFAULT '1' COMMENT '1：激活 0：禁用',
  `del` enum('0','1') DEFAULT '0' COMMENT '1:删除',
  `role` tinyint(2) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10 DEFAULT CHARSET=utf8;

SET FOREIGN_KEY_CHECKS = 1;

2:了解该项目主要是如何熟悉一个新框架的工作原理，如果快速开发，怎样搭建一个项目。
1）：框架的layout（网上查找，主要有两种方式，比较方便是通过写layout类），如下：
<?php
if (!defined('BASEPATH'))
    exit('No direct script access allowed');
class Layout {
    public $layout;
    function __construct($params = array('main')) {
        //本来是想在controller中加载这个类的时候顺便给构造函数传参设置要加载的布局文件，
        //结果看文档好像$this -> load -> library('**','**')的第二个参数必须得是数组才能给构造函数传参，
        //也许可以传字符串吧，有时间我再试试
        $this->layout = 'layouts' . DIRECTORY_SEPARATOR . $params[0];
    }
    function view($view, $data = null, $flag = false) {
        $ci = &get_instance();
        $data['content'] = $ci->load->view($view, $data, true); 
        //这里的第三个参数true代表不输出，如果是false就会输出，默认是false，
        //和thinkphp里的display和assign类似，这里用第三个参数来控制
        if ($flag) {
            $view = $ci->load->view($this->layout, $data, true);
            return $view;
        } else {
            $ci->load->view($this->layout, $data, false);
        }
    }
}
?>
在Controller中定义公共类My_Controller继承CI_Controller，在构造函数中直接加载
if (!defined('BASEPATH'))
    exit('No direct script access allowed');
class MY_Controller extends CI_Controller {
    protected $_data = [];
    function __construct() {
        parent::__construct();
        $this->load->model('user');
        $this->load->helper('url');
        $this->load->library('Layout', array('main'));
        if (!$this->user->is_logged_in()) {
            redirect('Login');
        }
    }
2）：在ci如何加载css,js，image等等公共文件，在对应的模块中helper中可以扩展url，我的扩展如下（我是使用bootstrap进行搭建后台）：
<?php

defined('BASEPATH') OR exit('No direct script access allowed');

/**
 * CodeIgniter URL Helpers
 *
 * @package		CodeIgniter
 * @subpackage	Helpers
 * @category	Helpers
 * @author		EllisLab Dev Team
 * @link		http://codeigniter.com/user_guide/helpers/url_helper.html
 */
// ------------------------------------------------------------------------
// ------------------------------------------------------------------------
if (!function_exists('base_url')) {
    function base_url($uri = '', $protocol = NULL) {
        return get_instance()->config->base_url($uri, $protocol);
    }
}
if (!function_exists('css_url')) {
    function css_url($uri = '') {
        $CI = & get_instance();
        $css_string = "<link rel='stylesheet' type='text/css' href='" . $CI->config->base_url("/../public/admin/css" . $uri) . "' media='all'>";
        return $css_string;
    }
}

if (!function_exists('javascript_url')) {
    function javascript_url($uri = '') {
        $CI = & get_instance();
        $javascript_string = "<script type='text/javascript' src='" . base_url("/../public/admin/javascript" . $uri) . "'></script>";
        return $javascript_string;
    }
}

if (!function_exists('bootstrap_url')) {
    function bootstrap_url($uri = '',$type = 'css') {
        $CI = & get_instance();
        if($type == 'css'){
            $return_string = "<link rel='stylesheet' type='text/css' href='" . $CI->config->base_url("/../public/admin/bootstrap" . $uri) . "' media='all'>";
        }elseif($type == 'javascript'){
            $return_string = "<script type='text/javascript' src='" . base_url("/../public/admin/bootstrap" . $uri) . "'></script>";
        }else{
            $return_string = "<link rel='stylesheet' type='text/css' href='" . $CI->config->base_url("/../public/admin/bootstrap" . $uri) . "' media='all'>";
        }
        return $return_string;
    }
}
3）：在layout定义layout视图文件，具体看code
注意：加载url中助手类中自定义方法，需要$this->load->helper('url');例如
<?php echo css_url('/jquery-ui.min.css');?>
<?php echo bootstrap_url('/bower_components/bootstrap/dist/css/bootstrap.min.css'); ?>
<?php echo bootstrap_url('/bower_components/jquery/dist/jquery.min.js','javascript'); ?>

3，具体的ci项目是如何进行工作，参考codeigniter手册以及项目代码

4，时间匆忙，也属于学习ci框架阶段，可能有错误或者code有问题的地方，尽请谅解，后面继续完善


