## 一.工程
### 1. 创建工程

```http
POST /api/proj
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| name      	   | String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| pid           | Int      |	false    |       父工程id |

 response:

```js
{
  "errcode": 0,
  "projId" : 32,
}
```

### 2. 获取工程
```http
GET /api/proj/{projId}
```

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"id" : 32,
  			"name"	: "东方之门站附属结构B区",
  			"description" : "位于xxxxx",
  			"createDate" : 1463560345123(精确到毫秒),
  			"pid" : 1,
  			"isLeaf" : 1,
  		   },
}
```

or

```js
{
  "errcode": 1002,
  "errmsg" : "工程不存在",
}
```
### 3. 修改工程
```http
PUT /api/proj/{projId}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| name      	   | String	|	false    |          名称  |
| description   | String   |	false    |           描述 |
| pid           | Int      |	false    |       父工程id |
 response:

```js
{
  "errcode": 0,
}
```

or

```js
{
  "errcode": 1002,
  "errmsg" : "工程不存在",
}
```

### 4. 删除工程
```http
DELETE /api/proj/{projId}
```
 response:

```js
{
  "errcode": 0,
}
```

or

```js
{
  "errcode": 1002,
  "errmsg" : "工程不存在",
}
```
### 5. 获取工程树
```http
GET /api/proj/tree
```

 response:

```js
{
  "errcode": 0,
  "data" : {
		projTree:[
			{
			  "id" : 1,
			  "name" : "星港街隧道工程二标",
			  "description" : "这个项目是xxxx",
			  "createDate" : 1463560345123,
			  "subProjs" : [
						{
							"id" : 32,
							"name" : "东方之门站附属结构B区",
							"description" : "位于xxxxx",
							"createDate" : 1463560345123,
						},
						{
							"id" : 33,
							"name" : "东方之门站附属结构C区",
							"description" : "位于xxxxx",
							"createDate" : 1463560345123,
						},	
						...
				],
			 },
			 ...
		],
    },
}
```

or

```js
{
  "errcode": 1003,
  "errmsg" : "工程结构异常",
}
```
