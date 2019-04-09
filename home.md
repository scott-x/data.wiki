Welcome to the data wiki!

> When we develop our app, what we often use is the data, like user data is for login, blog data is for displaying the blog.
To save time, here are some quick ways to build your data.

### user.sql
```
drop database if exists myTest;
create database myTest DEFAULT CHARACTER SET 'UTF8';
use myTest;
-- drop table if exists users;
create table users(
  id int auto_increment key comment '用户编号',
  username varchar(50) not null comment '用户名',
  password varchar(50) not null comment '密码',
  nickname varchar(50) comment '昵称',
  age int comment '年龄',
  sex varchar(5) comment '性别',
  phone varchar(13) comment '电话',
  email varchar(20) comment '邮箱',
  createTime datetime comment '用户创建时间',
  updateTime datetime comment '用户上次更新时间',
  lastLogin datetime comment '用户上次登陆时间',
  userStatus int comment '用户账号状态 0 正常 ，1 锁定 ， 2 删除',
  remark text comment '备注'
)ENGINE=INNODB CHARSET=UTF8;

select * from users;
insert into 
users(username,password,nickname,age,sex,phone,email,createTime,updateTime,lastLogin,userStatus,remark) values
     ('zhangsan','zasds','章',18,'男','18320987665','zhangsan@22k.life','2019-03-09','2019-03-09','2019-03-09',0,'暂无'),
     ('莉丝','zawwdsds','利税',90,'女','18320987665','里斯@22k.life','2019-03-09','2019-03-09','2019-03-09',1,'暂无'),
     ('王武','sssd','章',32,'男','18320987665','wang5@22k.life','2019-03-09','2019-03-09','2019-03-09',2,'暂无'),
     ('admin','admin','super admin',22,'男','18320987665','admin@22k.life','2019-03-09','2019-03-09','2019-03-09',2,'暂无');
```
### quick import into the database
```
mysql -uroot -p < user.sql
```