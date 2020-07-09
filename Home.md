# JX3BOX 评论系统


## 系统要求

在mac, linux 进行的开发，windows没有测试，应该也可以。

- golang: v1.14+

## 编译与运行

```
cp config.demo.yml config.yml
# 修改 config.yml 里面的mysql配置为正式环境配置
go build -o app
# 查看可用查询参数 ./app -h
./app
```

'-server' 参数 | 说明  
-------|-------
main | 包含 评论接口，排行榜接口，成就接口，花价接口, jx3dat文件上传等
qq | qq机器人相关接口
j3cx | 游戏内的请求

## 开发与调试

## 接口文档
- 评论接口见 [文档](./DOCS/comments.md)
- 用户插件接口见 [文档](./DOCS/dbm.md)
- 副本排行接口见 [文档](./DOCS/fb.md)

## 奇遇接口

域名: next.jx3box.com

### 查询

```
PATH: /api/serendipity
URL Params：
    server 服务器名　默认为　""
    role 角色名　默认为　""
    serendipity 奇遇名　默认为空
    
    以上三个参数必须存在一个
    
    start int  时间戳,单位秒[javascript获取:Date.Now()/1000取整]   默认为７天前的时间点
    pageIndex 翻页参数　默认为１
    pageSize 每条记录条数，默认为10,最大不超过50
```


## 宏接口

### 游戏内查询某人的宏

```
域名: pull.j3cx.com
PATH: /api/macro/query
Method: GET
URL Params:
    name  查询参数 string 格式 '名字#宏名称' 【测试时可以使用 '名字-宏名称'】
```

### 网站宏排名


```
域名: next.jx3box.com
PATH: /api/macro/tops
Method: GET
URL Params:
    kungfu  心法id 必填
    size: 返回记录数量， 可选，不填默认 25
    sort 排序字段  可选。  选值:today, yesterday, before2, 30days, 7days 不填默认值为:7days

```

### 网站宏概览

```
域名: next.jx3box.com
PATH: /api/macro/overview
Method: GET
URL Params:
    size: 返回记录数量， 可选，不填默认 25
    sort 排序字段  可选。  选值:today, yesterday, before2, 30days, 7days 不填默认值为:7days
```


##　统计

### 上传统计

注意: 同一个ip的同一片文章的同一个动作10分钟内不重复统计

```
域名: next.jx3box.com
[废弃 PATH: /api/post/:pid/summary]
[废弃PATH params: pid　即文章id，必须为整形]
PATH: /api/summary-any/:anykey
Path params:   anykey string,自定义id, 不能为空
Method: GET
URL Params:
    type: 文章类型 值必须满足　正则 ^a-zA-Z\w*$ 即使用变量命名规则
    actions: 需要统计的动作　值必须满足　正则 ^a-zA-Z\w*$ 即使用变量命名规则
例如:
    https://next.jx3box.com/api/summary-any/成就-41?type=macro&actions=fav
```

### 获取统计

该接口设置了30秒查询缓存

```
域名: next.jx3box.com
[
废弃:
    PATH: /api/post/:pid/stat
    PATH params: pid　即文章id，必须为整形
]

PATH /api/summary-any/:anykey/stat
PATH params:  anykey string,自定义id, 不能为空

Method: GET
例如:
    https://next.jx3box.com/api/summary-any/成就-41/stat
```

## 科举题目查询

```
URL: /api/exam?search=大唐
Method: GET
URL Params: 
    search 查询关键字
```


# 趣味考试

## 题目
### 题目创建


```
URL: https://next.jx3box.com/api/question/create
Method POST
Post Body:
{
    title:"题目", //题目
    type:"radio", //类型 可用值  radio checkbox
    options:["好看", "一般", "不好看"], //选项数组   ["苹果", "香蕉", "鸡蛋", "葡萄"]
    answer: [0], //答案数组      [0,1,3]" 
    hardStar: 1, // 难度
    tags: ["PVE", "科技"]
    whyami:"因为所以" //答案解析
    pool: "common" //问题池, 默认为 "common",
}
```

进行该操作时,记得浏览器的cookie中需要合法token

demo:
```

var raw = JSON.stringify({"title":"题目","type":"radio","options":["好看","一般","不好看"],"answer":[0],"hardStar":1,"whyami":"因为所有","tags":["PVE","Test"],"pool":"common"});

var requestOptions = {
  method: 'POST',
  body: raw,
  redirect: 'follow'
};

fetch("https://next.jx3box.com/api/question/create", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```

### 修改题目状态 [审核通过, 审核不通过, 删除]

权限说明: 仅仅管理组有权限进行删除

注意: 测试接口时,请在浏览器里面 的cookie中需要合法的 管理组  token

```
URL: https://next.jx3box.com/api/question/:id/check
Method: PUT
URL内参数:
    id:  正整数 int  题目id
URL查询参数:
    action: string 动作, 可选值:  pass 审核通过,  reject 审核不通过, delete 删除问题 ［试题创建本人有删除权限］



例如:
对问题id为1

审核通过: https://next.jx3box.com/api/question/1/check?action=pass
审核不通过: https://next.jx3box.com/api/question/1/check?action=reject
删除问题: https://next.jx3box.com/api/question/1/check?action=delete
```

demo:

```
var requestOptions = {
  method: 'PUT'
};

fetch("http://localhost:51818/api/question/3/check?action=reject", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```

### 获取题目详情　［管理端使用，该详情包含答案］

权限说明: 仅仅管理组和试题创建者有权限获取该数据

```
URL: https://next.jx3box.com/api/question/:id
Method: GET

Demo:
    https://next.jx3box.com/api/question/3
```

### 获取题目列表

权限说明: 仅仅管理组有权限获取该数据

注意: 测试接口时,请在浏览器里面 的cookie中需要合法的 管理组  token

```
URL: https://next.jx3box.com/api/question/list
Method: GET
URL Query Params 查询参数:
   
   pageIndex: int 页码, 可选参数, 默认为 1,
   pageSize: int  每页记录数, 默认为 15, 为保证性能最大不超过30

    status:  　 -1 未通过审核，　0（待审核）,1（公开），2（不公开）,不传默认为所有
    title: 标题，模糊查询
    tag: 模糊查询，仅支持一个tag

例如:
    https://next.jx3box.com/api/question/list?pageIndex=1&pageSize=30
```

响应:

status code 为 200时:

```
{
    page:{
        index: 页码
　　　　　pageSize: 每页记录数
        total: 总数据条数
        pageTotal: 总页数
    },
    data:[
        {

            "id": 3, 
            "title": "题目",
            "type": "radio",
            "options": "[\"好看\",\"一般\",\"不好看\"]",
            "answer": "[\"好看\"]",
            "status": 0,  //  -2 已删除, -1 未通过审核, 0 未审核, 1 通过审核
            "hardStar": 1,
            "tags": "[\"PVE\",\"Test\"]",
            "pool": "common",
            "createTime": 1593832516,
            "createUserId": 6314,　// 题目创建者 id
            "createUser": "test",　　// 题目创建者
            "checkTime": 1593835907 // 审核操作时间
        },
        {
           .... 
        }
    ]
}
```

status code 非200时:
 
```
{
    code: 5xx,
    msg:"error message"
}
```


### 非管理员获取 获取已过审题目列表

权限说明: 仅仅管理组有权限获取该数据

注意: 测试接口时,请在浏览器里面 的cookie中需要合法的 管理组  token

```
URL: https://next.jx3box.com/api/question/public-list
Method: GET
URL Query Params 查询参数:
   
   pageIndex: int 页码, 可选参数, 默认为 1,
   pageSize: int  每页记录数, 默认为 15, 为保证性能最大不超过30

   title: 标题，模糊查询
   tag: 模糊查询，仅支持一个tag

例如:
    https://next.jx3box.com/api/question/publi-list?title=江湖传闻
```

响应:

status code 为 200时:

```
{
    page:{
        index: 页码
　　　　　pageSize: 每页记录数
        total: 总数据条数
        pageTotal: 总页数
    },
    data:[
        {

            "id": 3, 
            "title": "题目",
            "type": "radio",
            "options": "[\"好看\",\"一般\",\"不好看\"]",
            "answer": "[\"好看\"]",
            "status": 0,  //  -2 已删除, -1 未通过审核, 0 未审核, 1 通过审核
            "hardStar": 1,
            "tags": "[\"PVE\",\"Test\"]",
            "pool": "common",
            "createTime": 1593832516,
            "createUserId": 6314,　// 题目创建者 id
            "createUser": "test",　　// 题目创建者
            "checkTime": 1593835907 // 审核操作时间
        },
        {
           .... 
        }
    ]
}
```

status code 非200时:
 
```
{
    code: 5xx,
    msg:"error message"
}
```

### 题目修改

权限说明: 仅仅管理组和试题创建者有权限修改问题

注意: 测试接口时,请在浏览器里面 的cookie中需要合法的 管理组  token或试题创建者自己token

```
URL: https://next.jx3box.com/api/question/:id/update
Method PUT
URL 内参数　id 为试题id

Post Body:

{
    title:"题目", //题目
    type:"radio", //类型 可用值  radio checkbox
    options:["好看", "一般", "不好看"], //选项数组   ["苹果", "香蕉", "鸡蛋", "葡萄"]
    answer: [0], //答案数组      [0,1,3]" 
    hardStar: 1, // 难度
    tags: ["PVE", "科技"]
    whyami:"因为所以" //答案解析
    pool: "common" //问题池, 默认为 "common",
}
```

进行该操作时,记得浏览器的cookie中需要合法token

demo:
```


var raw = JSON.stringify({"title":"题目更新","type":"radio","options":["更新好看","更新一般","更新不好看"],"answer":[0],"hardStar":1,"whyami":"因为所有","tags":["PVE","Test"],"pool":"common"});

var requestOptions = {
  method: 'PUT',
  body: raw,
};

fetch("http://localhost:51818/api/question/3/update", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));

```

### 用户获取自己的创建的题目列表


权限说明: 仅登录有权获取该接口

注意: 测试接口时,请在浏览器里面 的cookie中需要合法的 token

```
URL: https://next.jx3box.com/api/question/my-list
Method: GET
URL Query Params 查询参数:
   pageIndex: int 页码, 可选参数, 默认为 1,
   pageSize: int  每页记录数, 默认为 15, 为保证性能最大不超过30

例如:
    https://next.jx3box.com/api/question/my-list?pageIndex=1&pageSize=30
```

响应:

status code 为 200时:

```
{
    page:{
        index: 页码
　　　　　pageSize: 每页记录数
        total: 总数据条数
        pageTotal: 总页数
    },
    data:[
        {

            "id": 3, 
            "title": "题目",
            "type": "radio",
            "options": "[\"好看\",\"一般\",\"不好看\"]",
            "answer": "[\"好看\"]",
            "status": 0,  //  -2 已删除, -1 未通过审核, 0 未审核, 1 通过审核
            "hardStar": 1,
            "tags": "[\"PVE\",\"Test\"]",
            "pool": "common",
            "createTime": 1593832516,
            "createUserId": 6314,　// 题目创建者 id
            "createUser": "test",　　// 题目创建者
            "checkTime": 1593835907 // 审核操作时间
        },
        {
           .... 
        }
    ]
}
```

status code 非200时:
 
```
{
    code: 5xx,
    msg:"error message"
}
```


## 试卷

### 试卷创建

权限说明: 仅仅管理组 有权限创建
```
Path: https://next.jx3box.com/api/question/exam-paper
Method:  POST
Request Body[post body]:

{
    "title":"paper title 题目", 
    "desc":" desc", //描述
    "qList":[1, 2, 3],　//问题id列表
    "answer": [0], 　
    "medalAward": 1,　//称谓
    "tags": ["PVE", "Test"], //标签
    "category":"common",　//类别，默认为空即可
    "corner": "corner"　//角标
}

```

demo:

```
var raw = JSON.stringify({"title":"paper title 题目","desc":" desc","questionList":[1,2,3],"medalAward":1,"tags":["PVE","Test"],"category":"common","corner":"corner"});

var requestOptions = {
  method: 'POST',
  body: raw,
};

fetch("http://localhost:51818/api/exam-paper", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```

### 获取试卷列表

权限说明: 仅仅管理组 有权限

```
Path: https://next.jx3box.com/api/question/exam-paper
Method:  GET

可用查询参数
    status:  　 -1 未通过审核，　0（待审核）,1（公开），2（不公开）,不传默认为所有
    title: 标题，模糊查询
    tag: 模糊查询，仅支持一个tag
    category: 精确匹配
    corner: 精确匹配
```



### 获取某张试卷　［用于修改］

权限说明: 仅仅管理组 有权限

```
Path: https://next.jx3box.com/api/question/exam-paper/:id
Method:  GET

demo:
    https://next.jx3box.com/api/question/exam-paper/1
```

### 修改某张试卷

权限说明: 仅仅管理组 有权限

```
Path: https://next.jx3box.com/api/question/exam-paper/:id
Method:  PUT
PUT Body:

{
    "title":"修改paper title 题目", 
    "desc":" desc", //描述
    "questionList":[1, 2, 3],　//问题id列表
    "answer": [0], 　
    "medalAward": 1,　//称谓
    "tags": ["PVE", "Test"], //标签
    "category":"common",　//类别，默认为空即可
    "corner": "corner"　//角标
}

demo:

var raw = JSON.stringify({"title":"update paper title 题目","desc":" desc","qList":[1,2,3],"medalAward":1,"tags":["PVE","Test"],"category":"common","corner":"corner"});

var requestOptions = {
  method: 'PUT',
  body: raw
};

fetch("http://localhost:51818/api/question/exam-paper/1", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));


```

### 修改试卷状态


```
Path: https://next.jx3box.com/api/question/exam-paper/:id/opt
Method:  PUT
URL Query params:
    
    action: string 动作，可选值，　delete 删除, public 公开，　private 非公开, restore 恢复到未审核状态
```

##  用户考试

### 用户获取公开的试卷列表


```
Path: https://next.jx3box.com/api/question/user-exam-paper
Method:  GET
URL Query 可用查询参数: 
        title: 标题，模糊查询
        tag: 模糊查询，仅支持一个tag
        category: 精确匹配
        corner: 精确匹配
```

response 

```
{
    "page": {
        "index": 1,
        "pageSize": 15,
        "total": 2,
        "pageTotal": 1
    },
    "data": [
        {
            "id": 4,
            "title": "测试试卷",
            "desc": "这是一个测试试卷，有三道题",
            "questionList": "[5,10,15]",
            "medalAward": 1,
            "status": 1,
            "tags": "[\"PVE\",\"副本\",\"Test\",\"乱七八糟\"]",
            "category": "",
            "corner": "official",
            "createTime": 1593996509,
            "createUserId": 172,
            "createUser": "枫瑞",
            "history": { // 该字段为空，则表明用户没有做过该试卷
                "id": 3,
                "userId": 6314,
                "questionPaperId": 4,
                "questionCount": 3, //实际包含的题目个数
                "questionRightCount": 1, //答对的个数
                "score": 33, //试卷得分
                "startTime": 1594108076, // 开始时间 
                "startTimeStr": "2020-07-07 15:47:56",
                "endTime": 1594108219, // 结束时间， 如果该时间为0，表示用户没有提交试卷，或者试卷未完成
                "endTimeStr": "2020-07-07 15:50:19"
            }
        },
        {
            "id": 2,
            "title": "paper title 题目",
            "desc": "desc",
            "questionList": "[1,2,3]",
            "medalAward": 1,
            "status": 1,
            "tags": "[\"PVE\",\"Test\"]",
            "category": "common",
            "corner": "corner",
            "createTime": 1593939303
        }
    ]
}
```

### 用户获取某张公开试卷的试题列表

对于没有过审的试卷　无法获取，返回404,

如果数据中的试题b包含了未审核或删除了试题，返回404

```
Path: https://next.jx3box.com/api/question/user-exam-paper/:id
Method:  GET
URL Query 可用查询参数: 
     details  是否包含问题详细信息
demo:
    包含每个问题详细　　https://next.jx3box.com/api/question/user-exam-paper/１?details
    仅包含每个问题id列表　　https://next.jx3box.com/api/question/user-exam-paper/１
```

### 【废弃】用户获取某张试卷的某个试题

对于没有过审的试卷　无法获取，返回404,

如果该试题状态为非过审状态，　那么返回404

如果该试卷中，不包含该试题，返回404

```
Path: https://next.jx3box.com/api/question/user-exam-paper/:id/q/:questionId
Method:  GET
URL内参数:
    id: 试卷id
    questionId: 试题id


demo:
   https://next.jx3box.com/api/question/user-exam-paper/1/q/2
```

### 【废弃】 用户答题-限制试卷 

仅登录用户可以答题

同一张试卷的同一个题目只提交一次

```
Path: https://next.jx3box.com/api/question/user-exam-paper/:id/q/:questionId/answer
Method:  POST
Post Body:
    
    {
        "answer": ["答案内容"]
    }

Response:

    {
        "right": true, //对错
        "question": {
            "id": 5,
            "type": "radio",
            "answerList": [1],
            "status": 1,
            "hardStar": 4,
            "pool": "common",
            "whyami": "<p>=(50%*205%+50%*100%)/(40%*185%+60%*100%)-100%</p>\n<p>=13.81%</p>",
            "createTime": 1593848369,
            "createUserId": 1037,
            "createUser": "纯阳攻略组",
            "checkTime": 1593946459
        }
    }
```

### 用户答题-不限制限制试卷 

仅登录用户可以答题

同一个题目只能提交一次

```
Path: https://next.jx3box.com/api/question/user-exam-paper/q/:questionId/answer
Method:  POST
Post Body:
    
    {
        "answer": ["答案内容"]
    }

Response:

    {
        "right": true, //对错
        "question": {
            "id": 5,
            "type": "radio",
            "answerList": [1],
            "status": 1,
            "hardStar": 4,
            "pool": "common",
            "whyami": "<p>=(50%*205%+50%*100%)/(40%*185%+60%*100%)-100%</p>\n<p>=13.81%</p>",
            "createTime": 1593848369,
            "createUserId": 1037,
            "createUser": "纯阳攻略组",
            "checkTime": 1593946459
        }
    }
```

### 【废弃】 用户提交试卷  

未完成题目不允许提交。
强制提交需要加参数 `?force`

```
URL https://next.jx3box.com/api/question/user-exam-paper/:paperId/i-finish
Method GET

提交试卷
例如: https://next.jx3box.com/api/question/user-exam-paper/4/i-finish

强制提交
例如: https://next.jx3box.com/api/question/user-exam-paper/4/i-finish?force
```

### 用户一次性提交试卷的所有答案

注意问题id用字符串

```
URL: https://next.jx3box.com/api/question/user-exam-paper/:paperId/i-finish-all
Method: POST
POST body:

{
    "5": ["13.81%"],
    "10": ["x"],
    "15": ["12"]
}
```

### 用户回顾试卷 [获取一张已完成试卷的内容和答案]

```
URL: https://next.jx3box.com/api/question/user-exam-paper/:paperId/i-need-answer
Method: GET
```

Response:

```
{
    "paper": { //试卷详情
        "id": 4,
        "title": "测试试卷",
        "desc": "这是一个测试试卷，有三道题",
        "questionList": "[5,10,15]",
        "questionIdList": [
            5,
            10,
            15
        ],
        "questionDetailList": [
            {
                "id": 5,
                "title": "面板会心率40%，会心效果185%，下了个破苍穹(不考虑期声)，加了10%会心率，20%会心效果，（假设仅会出现会心和不会心两种结果时）计算破苍穹BUFF对技能(没会心秘籍)伤害的期望提升率",
                "type": "radio",
                "options": "[\"10%\",\"13.81%\",\"11.38%\",\"13.18%\"]",
                "answerList": [
                    1
                ],
                "status": 1,
                "hardStar": 4,
                "tags": "[\"PVE\",\"PVP\"]",
                "pool": "common",
                "whyami": "xxx",
                "createTime": 1593848369,
                "createUserId": 1037,
                "createUser": "纯阳攻略组",
                "checkTime": 1593946459,
                "myAnswer": [ //用户的答案
                    1
                ],
                "myAnswerIsRight": true //用户是否回答正确
            },
    "score": { //得分情况
        "id": 6,
        "userId": 6314,
        "questionPaperId": 4,
        "questionCount": 3,
        "questionRightCount": 1,
        "score": 33,
        "startTime": 1594135053,
        "startTimeStr": "2020-07-07 23:17:33",
        "endTime": 1594135065,
        "endTimeStr": "2020-07-07 23:17:45",
        "CoastTime": 12
    }
}
```

### 用户获取考试完成的试卷列表

```
URL https://next.jx3box.com/api/question/user-exam-paper/history
Method GET
```

### 获取考试成就排行

```
URL: https://next.jx3box.com/api/question/user-exam-paper/:paperId/rank
Method: GET

Demo:
    https://next.jx3box.com/api/question/user-exam-paper/4/rank
```