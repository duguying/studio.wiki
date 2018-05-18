# 安装

## 查询应用状态

GET `/api/app/state`

**response**

```json
{
    "ok": true,
    "state": 0
}
```

state | 含义
------|-------
0     | 未安装
1     | 已安装

## 安装应用

POST `/api/app/install`

**request**

```json
{
    "http_port": 4000,
    "db_type": "mysql",
    "db_host": "127.0.0.1",
    "db_port": 3306,
    "db_name": "blog",
    "db_user": "blog",
    "db_password": ""
}
```

名称   | 是否必须 | 含义
------|---------|-------
http_port | 是 | 安装后的 http 服务端口
db_type | 是 | 数据库类型，支持 `mysql` 或 `sqlite`
db_host | 否 | mysql 数据库地址
db_port | 否 | mysql 数据库端口
db_name | 否 | mysql 数据库名称
db_user | 否 | mysql 数据库用户名
db_password | 否 | mysql 数据库密码

**response**

```json
{
    "ok": true
}
```

**说明**

用户请求安装应用接口后，应用安装完成会自动重启

# 用户

## 用户登录

POST `/api/user_login`

**request**

```json
{
    "username": "",
    "password": ""
}
```

**response**

```json
{
    "ok": true
}
```

```plaintext
cookie

[sid] --> 0cde1aaa8bb2b5f202c58371bbca9e50
```

## 用户登出

POST `/api/admin/user_logout`

**request(login require)**

(empty)

**response**

```json
{
    "ok": true
}
```

## 用户名占用匹配

GET `/api/username_check?username=test`

名称 | 是否必须 | 含义
----|---------|-------
username | 是 | 待匹配的用户名

## 用户找回密码

POST `/api/user_get_password`

## 用户注册

POST `/api/register`

**request**

```json
{
    "username": "",
    "password": "",
    "email": "",
    "phone": ""
}
```

名称 | 是否必须 | 含义
-------|--------|------
username | 是 | 用户名
email | 是 | Email
password | 是 | 密码
phone | 否 | 手机

**response**

```json
{
    "ok": true
}
```

# 文章

## 添加文章草稿

## 发布草稿文章

## 修改文章

## 文章列表

## 获取文章

## 删除文章

