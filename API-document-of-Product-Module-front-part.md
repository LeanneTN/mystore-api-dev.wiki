### 1. 商品详情

#### Request

- Method: **GET**
- URL: `/product/detail`
- Parameters:

```json
productId
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "id": 5,
        "categoryId": 100028,
        "name": "百事可乐 Pepsi 汽水",
        "subtitle": "碳酸饮料 330ml*24听 (新老包装随机发货) 百事出品",
        "mainImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
        "subImages": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg,42b1b8bc-27c7-4ee1-80ab-753d216a1d49.jpeg,2f1b3de1-1eb1-4c18-8ca2-518934931bec.jpeg",
        "detail": "<p>产品描述</p>",
        "price": 45.90,
        "stock": 9999,
        "status": 1,
        "createTime": "2020-04-13 19:07",
        "updateTime": "2020-04-13 21:45",
        "parentCategoryId": 100005,
        "imageServer": "XXX,YYY,ZZZ"
    }
}
```

- failure

```json
{
    "code": 1,
    "message": "产品不存在或已删除"
}
```

### 2. 商品列表

#### Request

- Method: **GET**
- URL: `/product/list`
- Parameters:

```json
categoryId, keyword, orderBy, pageNum, pageSize
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "records": [
            {
                "id": 1,
                "categoryId": 100012,
                "name": "Apple 苹果 iPhone 13 支持移动联通电信 5G手机 双卡双待 粉色 全网通128GB（官方标配) 无赠品",
                "subtitle": "现货速发【国行正品，全新未拆封未激活】晒单享好礼！赠20WPD快充头+15W磁吸无线充+壳膜套装！",
                "mainImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",
                "price": 5469.00,
                "status": 1,
                "imageServer": "XXX,YYY,ZZZ"
            },
            {
                "id": 3,
                "categoryId": 100018,
                "name": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                "subtitle": "新秀丽集团日进行中！7.26-7.27满299减50，叠享会员券100元；更有实付满赠电脑包、抱枕等豪礼；首发奢华拉杆箱12期免息；专区限时折上九折；立即抢购！",
                "mainImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                "price": 2322.00,
                "status": 1,
                "imageServer": "XXX,YYY,ZZZ"
            }
        ],
        "total": 5,
        "size": 2,
        "current": 1,
        "orders": [],
        "optimizeCountSql": true,
        "searchCount": true,
        "countId": null,
        "maxLimit": null,
        "pages": 3
    }
}
```

- failure

```json
{
    "code": 10,
    "message": "ARGUMENT_ILLEGAL"
}
```

