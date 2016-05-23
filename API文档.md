# API文档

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
GET /api/proj/{id}
```

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"id" : 32,
  			"name"	: "东方之门站附属结构B区",
  			"description" : "位于xxxxx",
  			"createDate" : 1463560345123,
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

## 二.测点
### 1. 创建测点

```http
POST /api/measurePoints
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| pointNo      	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| projId        | Int      |	true    |       所属分区id|
| type          | Int      |	true    | 测点类型（1.沉降;2.水平)|

 response:

```js
{
  "errcode": 0,
  "id" : 2,
}
```

### 2. 批量创建测点

```http
POST /api/measurePoints/addBatch
```
上传一个数组，以下是每个item的参数

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| pointNo      	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| projId        | Int      |	true    |       所属分区id|
| type          | Int      |	true    | 测点类型（1.沉降;2.水平)|

 response:

```js
{
  "errcode": 0,
}
```

### 2. 获取测点
```http
GET /api/measurePoints/{id}
```

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"id" : 2,
  			"pointNo"	: "ZQS1",
  			"description" : "围护桩顶",
  			"createDate" : 1463560345123,
  			"projId" : 32,
  			"type" : 1,
  		   },
}
```

### 3. 修改测点
```http
PUT /api/measurePoints/{id}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| pointNo      	| String	|	false    |          名称  |
| description   | String   |	false    |           描述 |

 response:

```js
{
  "errcode": 0,
}
```

### 4. 删除测点
```http
DELETE /api/measurePoints/{id}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| pointNo      	| String	|	false    |          名称  |
| description   | String   |	false    |           描述 |

 response:

```js
{
  "errcode": 0,
}
```

### 5. 获取测点列表
```http
GET /api/measurePoints
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| projId      	| Int	|	true    |          所属分区id  |
| type   | Int   |	true    |     测点类型（1.沉降;2.水平位移) |

 response:

```js
{
  "errcode": 0,
  "data" : {
		measurePoints:[
			{
				"id" : 2,
	  			"pointNo"	: "ZQS1",
	  			"description" : "围护桩顶",
	  			"createDate" : 1463560345123,
	  			"projId" : 32,
	  			"type" : 1,
				],
			 },
			 ...
		],
    },
}
```
