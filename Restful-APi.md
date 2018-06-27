> 好的API设计需要支持以下两点

- 平台无关性：任何客户端都可以调用，并且能够进行数据格式交互
- 服务无关性：与客户端应用分开独立，已经存在的客户端应用程序不应该根据api的修改而需要变更

> Representational State Transfer(REST)

- Rest不依赖于任何协议，包括http，是构建基于超媒体的分布式系统的体系结构风格
- 多数依赖http，因为http是一个公开的标准

> Main design Principles of Restful Apis

- Rest Apis是为资源而设计的APi,客户端能够通过api访问任何资源（例如：对象、数据、服务等）
- 作为一个URI，每一个资源有唯一的标识。例如：https://demo.com/orders/1
- 客户端与服务的交互，实在交互资源的状态.
- Rest apis应该统一接口（api与service对资源的操作要统一），有助于client与service的解耦与实现。例如：基于http的api，就应该使用标准的http methods（GET POST PUT PATCH DELETE），以及对资源的操作
- 使用无状态的请求模型。每一个请求应该是一个atomic操作，所有的信息需要资源自给存储
- rest api对于资源的表示应该多用http，或者说是用http驱动,例如：订单的展示，包括了更新和获取两个http

```
{
    "orderID":3,
    "productID":2,
    "quantity":4,
    "orderValue":16.60,
    "links": [
        {"rel":"product","href":"http://adventure-works.com/customers/3", "action":"GET" },
        {"rel":"product","href":"http://adventure-works.com/customers/3", "action":"PUT" } 
    ]
} 
```

> rest api的设计级别

```
1. 定义一个URI，所有的操作都是Post
2. 对于每个资源，创建独立的resources
3. 根据http method 分开创建resources的操作(常用的)
4. 使用超媒体（hypermedia）
```

> 围绕资源设计API

- api应该依赖于资源 URI，而不是定义一个名词+URI

```
http://adventure-works.com/orders // Good
http://adventure-works.com/create-order // Avoid
```

- api应该是一个"资源"的操作，不能误解为是一个实体或是数据库一张表的操作，比如：Order,对于client就是一个对象，但是新建一个订单实际会操作很多表或涉及到很多实体
- 关于集合与某个单独对象涉及api最佳实践是通过id区分，例如：/orders(订单列表) /orders/3(id==3的订单) 
- 避免使用“collection/item/collection”复杂的URI
- 应该平衡api操作资源的力度

> 依赖http methods定义操作

- 一个例子说明

| Resource        | POST           | GET  | PUT  | DELETE |
| ------------- |:-------------:| -----:|-----:|-----:|
| /customers      | Create a new customer | Retrieve all customers | Bulk update of customers | Remove all customers |
| /customers/1      | Error      |   Retrieve the details for customer 1 |Update the details of customer 1 if it exists | Remove customer 1 |
| /customers/1/orders | Create a new order for customer 1      |    Retrieve all orders for customer 1 |Bulk update of orders for customer 1 | Remove all orders for customer 1 |

- POST:创建一个资源
- PUT: 创建或更新一个已经存在的资源
- PATCH: 更新一个已经存在的资源，保证是幂等的

> http语法

- 媒体类型MIME（media types）,非二进制一般支持JSON/xml,对应请求以及相应头中的Content-Type,如果不支持MIME，返回415，请求可以指定Accept: application/json，如果server不能匹配，返回406

```
Content-Type: application/json; charset=utf-8
Content-Type:  application/xml; charset=utf-8
```

- GET:success-200 resource_not_found-404
- POST:create_new_resource-201 does_some_processing_but_not_create_resource-200 no_result_return-204 invalid_request_data-400
- PUT: 基本与POST类似，如果不能够更新资源，考虑返回409
- DELETE： delete_success-204 resource_not_found-404

> 其他参考

[文章地址](https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design) 