# API文档

###接口目录
- [工程](#proj) 
- [监测项](#monitorItems) 
- [监测表单](#monitorSheets) 
- [监测分区](#monitorArea) 
- [测点](#measurePoints) 
- [测量起始时间](#monitorDate) 
- [数据excel导出](#exportExcel)
- [沉降](#sedimentations)
- [水平位移](#shifting)
- [轴力](#axialForces)
- [水位](#waterLevels)

## <a name="proj"/>一.工程</a>
### 1. 创建工程

```http
POST /api/proj
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| name      	   | String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| pid           | Int      |	true    |       父工程id.无父工程时pid为0 |

 response:

```js
{
  "errcode": 0,
  "id" : 32,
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
  		   },
}
```

or

```js
{
  "errcode": 1002,
  "msg" : "工程不存在",
}
```
### 3. 修改工程
```http
PUT /api/proj
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| id            | Int      |	true    |         工程id |
| name      	   | String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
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
  "msg" : "工程不存在",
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
  "msg" : "工程不存在",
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
  "data" : [
			{
			  "id" : 1,
			  "name" : "星港街隧道工程二标",
			  "description" : "这个项目是xxxx",
			  "createDate" : 1463560345123,
			  "subProjs" : [
						{
							"id" : 32,
							"name" : "东方之门站附属结构1",
							"description" : "位于xxxxx",
							"createDate" : 1463560345123,
							"subProjs" : null
						},
						{
							"id" : 33,
							"name" : "东方之门站附属结构2",
							"description" : "位于xxxxx",
							"createDate" : 1463560345123,
							"subProjs" : null
						},	
						...
				],
			 },
			 ...
		],
}
```

or

```js
{
  "errcode": 1003,
  "msg" : "工程结构异常",
}
```

## <a name="monitorItems"/>二.监测项</a>
### 1. 创建监测项

```http
POST /api/monitorItems
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| name        	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| projId        | Int      |	true    |       所属工程id|

 response:

```js
{
  "errcode": 0,
  "id" : 2,
}
```


### 2. 获取监测项
```http
GET /api/monitorItems/{id}
```

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"id" : 2,
  			"name"	: "轨道保护",
  			"description" : "就是轨道保护",
  			"createDate" : 1463560345123,
  			"projId" : 32,
  		   },
}
```

### 3. 修改监测项
```http
PUT /api/monitorItems
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| id            | Int      |	true    |         检测项id |
| name      	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |

 response:

```js
{
  "errcode": 0,
}
```

### 4. 删除监测项
```http
DELETE /api/monitorItems/{id}
```
 response:

```js
{
  "errcode": 0,
}
```

### 5. 获取监测项列表
```http
GET /api/monitorItems
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| projId      	| Int	|	true    |          所属工程id  |


 response:

```js
{
  "errcode": 0,
  "data" : [
			{
				"id" : 2,
	  			"name"	: "轨道保护",
	  			"description" : "就是轨道保护",
	  			"createDate" : 1463560345123,
	  			"projId" : 32,
			 },
			 ...
		],
}
```

## <a name="monitorSheets"/>三.监测表单</a>
### 1. 创建监测表单

```http
POST /api/monitorSheets
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| name        	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| mItemId        | Int      |	true    |       所属监测项id|
| type          | Int      |	true    | [测点类型](常量及错误代码)（1.沉降;2.水平;3.轴力;4.水位)|

 response:

```js
{
  "errcode": 0,
  "id" : 2,
}
```


### 2. 获取监测表单
```http
GET /api/monitorSheets/{id}
```

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"id" : 2,
  			"name"	: "沉降",
  			"description" : "就是沉降啊",
  			"createDate" : 1463560345123,
  			"mItemId" : 32,
  			"type" : 1,
  		   },
}
```

### 3. 修改监测表单
```http
PUT /api/monitorSheets
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| id            | Int      |	true    |         检测表单id |
| name      	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |

 response:

```js
{
  "errcode": 0,
}
```

### 4. 删除监测表单
```http
DELETE /api/monitorSheets/{id}
```
 response:

```js
{
  "errcode": 0,
}
```

### 5. 获取监测表单列表
```http
GET /api/monitorSheets
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mItemId      	| Int	|	true    |          所属监测项id  |


 response:

```js
{
  "errcode": 0,
  "data" : [
			{
			"id" : 2,
  			"name"	: "沉降",
  			"description" : "就是沉降啊",
  			"createDate" : 1463560345123,
  			"mItemId" : 32,
  			"type" : 1,
			 },
			 ...
		],
}
```

## <a name="monitorArea"/>四.监测分区</a>
### 1. 创建监测分区

```http
POST /api/monitorArea
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| name        	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |
| mSheetId        | Int      |	true    |       所属监测表单id|

 response:

```js
{
  "errcode": 0,
  "id" : 2,
}
```


### 2. 获取监测分区
```http
GET /api/monitorArea/{id}
```

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"id" : 2,
  			"name"	: "沉降分区A",
  			"description" : "就是沉降分区A啊",
  			"createDate" : 1463560345123,
  			"mSheetId" : 32,
  		   },
}
```

### 3. 修改监测分区
```http
PUT /api/monitorArea
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| id            | Int      |	true    |         监测分区id |
| name      	| String	|	true    |          名称  |
| description   | String   |	true    |           描述 |

 response:

```js
{
  "errcode": 0,
}
```

### 4. 删除监测分区
```http
DELETE /api/monitorArea/{id}
```
 response:

```js
{
  "errcode": 0,
}
```

### 5. 获取监测分区列表
```http
GET /api/monitorArea
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId      	| Int	|	true    |          所属监测表单id  |


 response:

```js
{
  "errcode": 0,
  "data" : [
			{
  			"id" : 2,
  			"name"	: "沉降分区A",
  			"description" : "就是沉降分区A啊",
  			"createDate" : 1463560345123,
  			"mSheetId" : 32,
  		   },
			 ...
		],
}
```

## <a name="measurePoints"/>五.测点</a>
### 1. 创建测点

```http
POST /api/measurePoints
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| pointNo      	| String	|	true    |          测点编号  |
| pointAlias      	| String	|	true    |          测点号缩写  |
| description   | String   |	true    |           描述 |
| mAreaId        | Int      |	true    |       所属分区id, 无所属分区，areaId为0|
| type          | Int      |	true    | [测点类型](常量及错误代码)（1.沉降;2.水平;3.轴力;4.水位)|
| mSheetId        | Int      |	true    |       所属监测表单id|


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

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属监测表单id|
| type          | Int      |	true    | [测点类型](常量及错误代码)（1.沉降;2.水平;3.轴力;4.水位)|
| data          | Array      |	true    | 以下是每个item的参数|
| pointNo      	| String	|	true    |          测点编号  |
| pointAlias      	| String	|	true    |          测点号缩写  |
| description   | String   |	true    |           描述 |
| mAreaId        | Int      |	true    |       所属分区id|



 response:

```js
{
  "errcode": 0,
  "data" : [2,3,4,...],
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
  			"pointAlias" "250",
  			"description" : "围护桩顶",
  			"createDate" : 1463560345123,
  			"mSheetId" : 32,
  			"mAreaId" : 32,
  			"type" : 1,
  		   },
}
```

### 3. 修改测点
```http
PUT /api/measurePoints
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| id            | Int      |	true    |         测点id |
| pointNo      	| String	|	true    |          测点编号  |
| pointAlias      	| String	|	true    |          测点号缩写  |
| description   | String   |	true    |           描述 |
| mAreaId        | Int      |	true    |       所属分区id|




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
| mSheetId      	| Int	|	true    |          所属分区id  |


 response:

```js
{
  "errcode": 0,
  "data" : [
			{
				"id" : 2,
	  			"pointNo"	: "ZQS1",
	  			"pointAlias" "250",
	  			"description" : "围护桩顶",
	  			"createDate" : 1463560345123,
	  			"mSheetId" : 32,
	  			"mAreaId" : 32,
	  			"type" : 1,
				],
			 },
			 ...
		],
}
```


## <a name="monitorDate"/>六.测量开始时间</a>
### 1. 获取工程测量开始时间及当前时间
```http
GET /api/monitorDate/proj
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| projId      	| Int	|	true    |          工程id  |

 response:

```js
{
  "errcode": 0,
  "data" : {
  		"dateString" : "2016-05-29",
  		"firstDateString" : "2016-05-01"(空为当前无测量数据),
  }
}
```

### 2. 获取监测项测量开始时间及当前时间
```http
GET /api/monitorDate/mItem
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mItemId      	| Int	|	true    |          监测项id  |

 response:

```js
{
  "errcode": 0,
  "data" : {
  		"dateString" : "2016-05-29",
  		"firstDateString" : "2016-05-01"(空为当前无测量数据),
  }
}
```

### 3. 获取监测表单测量开始时间及当前时间
```http
GET /api/monitorDate/mSheet
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId      	| Int	|	true    |          监测表单id  |

 response:

```js
{
  "errcode": 0,
  "data" : {
  		"dateString" : "2016-05-29",
  		"firstDateString" : "2016-05-01"(空为当前无测量数据),
  }
}
```

## <a name="exportExcel"/>七.数据excel导出</a>
### 1.工程导出excel
```http
GET /page/exportExcel/proj
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| projId      	| Int	|	true    |         工程id  |
| dateString     | String	|	true |  数据日期，yyyy-MM-dd

### 2.工程监测项导出excel
```http
GET /page/exportExcel/mItem
```

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mItemId      	| Int	|	true    |          监测项id  |
| dateString     | String	|	true |  数据日期，yyyy-MM-dd



## <a name="sedimentations"/>八.沉降</a>
### 1. 批量添加、覆盖沉降数据

```http
POST /api/sedimentations
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属表单id|
| dateString    | String	|	true    |   数据日期yyyy-MM-dd,例 2016-02-14  |
| data| Array	|	true    |          以下是每个item的参数  |

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| measurePointId| Int	|	true    |          所属测点id  |
| heightValue   | Float   |	true    |           沉降数值 |


response:

```js
{
  "errcode": 0,
  "data" : [2,3,4,...],
}
```

### 2. 获取沉降数据
```http
GET /api/sedimentations
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId      	| Int	|	true    |          所属监测表单id  |
| dateString     | String	|	true |  数据日期，yyyy-MM-dd

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"title" : "工程名",
  			"subTitle" : "子工程名",
  			"currentIssue" : 3,
  			"previousIssue" : 2,
  			"dateString" : "2016-07-15",
  			"previousDateString" : "2016-07-14",
  			"firstDateString" : "2016-07-12",
  			"area" : [
  				{
				  "id" : 4,
				  "name" : "分区1",
				  "description" : "这是分区1",
				 },
				 ...
  			],
  			"items" : [
	  			{
				  "id" : 1,
				  "pointNo" : "ZQS1",
				  "pointAlias" "250",
				  "measurePointId" : 31,
				  "mAreaId" : 4,
				  "currentValue" : 121.1123,
				  "previousValue" : 121.2321,
				  "firstValue" : 121.4311,
				  "description" : "护栏",
				 },
				 ...
  			],
	}
}
```

### 3. 修改沉降数据
```http
PUT /api/sedimentations/{id}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| heightValue   | Float   |	true    |           沉降数值 |

 response:

```js
{
  "errcode": 0,
}
```

## <a name="shifting"/>九.水平位移</a>
### 1. 批量添加、覆盖水平位移数据

```http
POST /api/shifting
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属表单id|
| dateString    | String	|	true    |   数据日期yyyy-MM-dd,例 2016-02-14  |
| data| Array	|	true    |          以下是每个item的参数  |

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| measurePointId| Int	|	true    |          所属测点id  |
| northValue   | Float   |	true    |           northValue |
| eastValue   | Float   |	true    |           eastValue |

response:

```js
{
  "errcode": 0,
  "data" : [2,3,4,...],
}
```

### 2. 获取水平位移数据
```http
GET /api/shifting
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属表单id|
| dateString     | String	|	true |  数据日期，yyyy-MM-dd

 response:

response:

```js
{
  "errcode": 0,
  "data" : {
  			"title" : "工程名",
  			"subTitle" : "子工程名",
  			"currentIssue" : 3,
  			"previousIssue" : 2,
  			"dateString" : "2016-07-15",
  			"previousDateString" : "2016-07-14",
  			"firstDateString" : "2016-07-12",
  			"area" : [
  				{
				  "id" : 4,
				  "name" : "分区1",
				  "description" : "这是分区1",
				 },
				 ...
  			],
  			"items" : [
	  			{
				  "id" : 1,
				  "pointNo" : "ZQS1",
				  "pointAlias" "250",
				  "measurePointId" : 31,
				  "mAreaId" : 4,
				  "currentNorthValue" : 121.1123,
			  	  "currentEastValue" : 121.2321,
			  	  "previousNorthValue" : 121.4311,
			  	  "previousEastValue" : 121.1123,
			  	  "firstNorthValue" : 121.2321,
			  	  "firstEastValue" : 121.4311,
			  	  "description" : "护栏",
				 },
				 ...
  			],
	}
}
```

### 3. 修改水平位移数据
```http
PUT /api/shifting/{id}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| eastValue   | Float   |	true    |           东西向数值 |
| northValue   | Float   |	true    |           南北向数值 |

 response:

```js
{
  "errcode": 0,
}
```

## <a name="axialForces"/>十.轴力</a>
### 1. 批量添加、覆盖轴力数据

```http
POST /api/axialForces
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属表单id|
| dateString    | String	|	true    |   数据日期yyyy-MM-dd,例 2016-02-14  |
| data| Array	|	true    |          以下是每个item的参数  |

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| measurePointId| Int	|	true    |          所属测点id  |
| forceValue   | Float   |	true    |           轴力数值 |


response:

```js
{
  "errcode": 0,
  "data" : [2,3,4,...],
}
```

### 2. 获取轴力数据
```http
GET /api/axialForces
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId      	| Int	|	true    |          所属监测表单id  |
| dateString     | String	|	true |  数据日期，yyyy-MM-dd

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"title" : "工程名",
  			"subTitle" : "子工程名",
  			"currentIssue" : 3,
  			"previousIssue" : 2,
  			"dateString" : "2016-07-15",
  			"previousDateString" : "2016-07-14",
  			"firstDateString" : "2016-07-12",
  			"area" : [
  				{
				  "id" : 4,
				  "name" : "分区1",
				  "description" : "这是分区1",
				 },
				 ...
  			],
  			"items" : [
	  			{
				  "id" : 1,
				  "pointNo" : "ZQS1",
				  "pointAlias" "250",
				  "measurePointId" : 31,
				  "mAreaId" : 4,
				  "currentValue" : 121.1123,
				  "previousValue" : 121.2321,
				  "firstValue" : 121.4311,
				  "description" : "护栏",
				 },
				 ...
  			],
	}
}
```

### 3. 修改轴力数据
```http
PUT /api/axialForces/{id}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| forceValue   | Float   |	true    |           轴力数值 |

 response:

```js
{
  "errcode": 0,
}
```

## <a name="waterLevels"/>十一.水位</a>
### 1. 批量添加、覆盖管口高程数据

```http
POST /api/defaultWaterLevels
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属表单id|
| data| Array	|	true    |          以下是每个item的参数  |

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| measurePointId| Int	|	true    |          所属测点id  |
| defaultValue   | Float   |	true    |           管口高程数值 |


response:

```js
{
  "errcode": 0,
}
```

### 2. 批量添加、覆盖水位高程数据

```http
POST /api/waterLevels
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId        | Int      |	true    |       所属表单id|
| dateString    | String	|	true    |   数据日期yyyy-MM-dd,例 2016-02-14  |
| data| Array	|	true    |          以下是每个item的参数  |

| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| measurePointId| Int	|	true    |          所属测点id  |
| levelValue   | Float   |	true    |           水位数值 |


response:

```js
{
  "errcode": 0,
  "data" : [2,3,4,...],
}
```

### 3. 获取水位高程数据
```http
GET /api/waterLevels
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| mSheetId      	| Int	|	true    |          所属监测表单id  |
| dateString     | String	|	true |  数据日期，yyyy-MM-dd

 response:

```js
{
  "errcode": 0,
  "data" : {
  			"title" : "工程名",
  			"subTitle" : "子工程名",
  			"currentIssue" : 3,
  			"previousIssue" : 2,
  			"dateString" : "2016-07-15",
  			"previousDateString" : "2016-07-14",
  			"firstDateString" : "2016-07-12",
  			"area" : [
  				{
				  "id" : 4,
				  "name" : "分区1",
				  "description" : "这是分区1",
				 },
				 ...
  			],
  			"items" : [
	  			{
				  "id" : 1,
				  "pointNo" : "ZQS1",
				  "pointAlias" "250",
				  "measurePointId" : 31,
				  "mAreaId" : 4,
				  "currentValue" : 121.1123,
				  "previousValue" : 121.2321,
				  "firstValue" : 121.4311,
				  "description" : "护栏",
				 },
				 ...
  			],
	}
}
```

### 4. 修改水位高程数据
```http
PUT /api/waterLevels/{id}
```
| param  | type  | required |  description |
|:------------- |:--------:|:------:| -------------:|
| levelValue   | Float   |	true    |           水位数值 |

 response:

```js
{
  "errcode": 0,
}
```