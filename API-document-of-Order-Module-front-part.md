### 1. 创建订单

#### Request

- Method: **POST**
- URL: `/order/create`
- Parameters:

```json
addressId
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "id": 121,
        "orderNo": 1660444869417,
        "userId": 1205530629,
        "paymentPrice": 104815.0,
        "paymentType": 1,
        "postage": 0,
        "status": 2,
        "paymentTime": "",
        "sendTime": "",
        "endTime": "",
        "closeTime": "",
        "createTime": "2022年08月14日 10:41:09",
        "updateTime": "2022年08月14日 10:41:09",
        "addressVO": {
            "id": 30,
            "userId": 1205530629,
            "addressName": "XXX",
            "addressPhone": "0731-88888888",
            "addressMobile": "18607310000",
            "addressProvince": "湖南",
            "addressCity": "长沙",
            "addressDistrict": "岳麓",
            "addressDetail": "中南大学",
            "addressZip": "410000",
            "createTime": "2022年08月01日 20:57:49",
            "updateTime": "2022年08月01日 20:57:54"
        },
        "orderItemVOList": [
            {
                "id": 9,
                "productId": 2,
                "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                "currentPrice": 1499.00,
                "quantity": 20,
                "totalPrice": 29980.00
            },
            {
                "id": 10,
                "productId": 3,
                "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                "currentPrice": 2322.00,
                "quantity": 30,
                "totalPrice": 69660.00
            },
            {
                "id": 11,
                "productId": 4,
                "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                "currentPrice": 72.00,
                "quantity": 40,
                "totalPrice": 2880.00
            },
            {
                "id": 12,
                "productId": 5,
                "productName": "百事可乐 Pepsi 汽水A",
                "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                "currentPrice": 45.90,
                "quantity": 50,
                "totalPrice": 2295.00
            }
        ]
    }
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
或
{
    "code": 1,
    "message": "创建订单失败"
}
```

### 2. 获取购物车中选中的商品列表

#### Request

- Method: **GET**
- URL: `/order/cart_item_list`
- Parameters:

```json
无
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "orderItemVOList": [
            {
                "id": null,
                "productId": 2,
                "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                "currentPrice": 1499.00,
                "quantity": 8,
                "totalPrice": 11992.00
            },
            {
                "id": null,
                "productId": 4,
                "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                "currentPrice": 72.00,
                "quantity": 8,
                "totalPrice": 576.00
            }
        ],
        "paymentPrice": 12568.0,
        "imageServer": "XXX"
    }
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
或
{
    "code": 1,
    "message": "购物车为空"
}
```

### 3. 获取订单详情

#### Request

- Method: **GET**
- URL: `/order/detail`
- Parameters:

```json
orderNo
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "id": 123,
        "orderNo": 1660465938280,
        "userId": 1205530629,
        "paymentPrice": 10252.00,
        "paymentType": 1,
        "postage": 0,
        "status": 2,
        "paymentTime": "",
        "sendTime": "",
        "endTime": "",
        "closeTime": "",
        "createTime": "2022年08月14日 16:32:18",
        "updateTime": "2022年08月14日 16:32:18",
        "addressVO": {
            "id": 31,
            "userId": 1205530629,
            "addressName": "YYY",
            "addressPhone": "0731-88888888",
            "addressMobile": "18607310000",
            "addressProvince": "湖南",
            "addressCity": "长沙",
            "addressDistrict": "岳麓",
            "addressDetail": "中南大学",
            "addressZip": "410000",
            "createTime": "2022年08月12日 09:19:54",
            "updateTime": "2022年08月12日 09:20:00"
        },
        "orderItemVOList": [
            {
                "id": 17,
                "productId": 2,
                "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                "currentPrice": 1499.00,
                "quantity": 2,
                "totalPrice": 2998.00
            },
            {
                "id": 18,
                "productId": 3,
                "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                "currentPrice": 2322.00,
                "quantity": 3,
                "totalPrice": 6966.00
            },
            {
                "id": 19,
                "productId": 4,
                "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                "currentPrice": 72.00,
                "quantity": 4,
                "totalPrice": 288.00
            }
        ],
        "imageServer": "XXX"
    }
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
或
{
    "code": 1,
    "message": "订单不存在"
}
```

### 4. 获取订单列表

#### Request

- Method: **GET**
- URL: `/order/list`
- Parameters:

```json
pageNum, pageSize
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
                "id": 122,
                "orderNo": 1660450605164,
                "userId": 1205530629,
                "paymentPrice": 104815.00,
                "paymentType": 1,
                "postage": 0,
                "status": 2,
                "paymentTime": "",
                "sendTime": "",
                "endTime": "",
                "closeTime": "",
                "createTime": "2022年08月14日 12:16:57",
                "updateTime": "2022年08月14日 12:16:57",
                "addressVO": {
                    "id": 30,
                    "userId": 1205530629,
                    "addressName": "XXX",
                    "addressPhone": "0731-88888888",
                    "addressMobile": "18607310000",
                    "addressProvince": "湖南",
                    "addressCity": "长沙",
                    "addressDistrict": "岳麓",
                    "addressDetail": "中南大学",
                    "addressZip": "410000",
                    "createTime": "2022年08月01日 20:57:49",
                    "updateTime": "2022年08月01日 20:57:54"
                },
                "orderItemVOList": [
                    {
                        "id": 13,
                        "productId": 2,
                        "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                        "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                        "currentPrice": 1499.00,
                        "quantity": 20,
                        "totalPrice": 29980.00
                    },
                    {
                        "id": 14,
                        "productId": 3,
                        "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                        "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                        "currentPrice": 2322.00,
                        "quantity": 30,
                        "totalPrice": 69660.00
                    },
                    {
                        "id": 15,
                        "productId": 4,
                        "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 72.00,
                        "quantity": 40,
                        "totalPrice": 2880.00
                    },
                    {
                        "id": 16,
                        "productId": 5,
                        "productName": "百事可乐 Pepsi 汽水A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 45.90,
                        "quantity": 50,
                        "totalPrice": 2295.00
                    },
                    {
                        "id": 17,
                        "productId": 2,
                        "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                        "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                        "currentPrice": 1499.00,
                        "quantity": 2,
                        "totalPrice": 2998.00
                    },
                    {
                        "id": 18,
                        "productId": 3,
                        "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                        "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                        "currentPrice": 2322.00,
                        "quantity": 3,
                        "totalPrice": 6966.00
                    },
                    {
                        "id": 19,
                        "productId": 4,
                        "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 72.00,
                        "quantity": 4,
                        "totalPrice": 288.00
                    },
                    {
                        "id": 20,
                        "productId": 2,
                        "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                        "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                        "currentPrice": 1499.00,
                        "quantity": 5,
                        "totalPrice": 7495.00
                    },
                    {
                        "id": 21,
                        "productId": 3,
                        "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                        "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                        "currentPrice": 2322.00,
                        "quantity": 5,
                        "totalPrice": 11610.00
                    },
                    {
                        "id": 22,
                        "productId": 5,
                        "productName": "百事可乐 Pepsi 汽水A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 45.90,
                        "quantity": 5,
                        "totalPrice": 229.50
                    }
                ],
                "imageServer": "XXX"
            },
            {
                "id": 123,
                "orderNo": 1660465938280,
                "userId": 1205530629,
                "paymentPrice": 10252.00,
                "paymentType": 1,
                "postage": 0,
                "status": 2,
                "paymentTime": "",
                "sendTime": "",
                "endTime": "",
                "closeTime": "",
                "createTime": "2022年08月14日 16:32:18",
                "updateTime": "2022年08月14日 16:32:18",
                "addressVO": {
                    "id": 31,
                    "userId": 1205530629,
                    "addressName": "YYY",
                    "addressPhone": "0731-88888888",
                    "addressMobile": "18607310000",
                    "addressProvince": "湖南",
                    "addressCity": "长沙",
                    "addressDistrict": "岳麓",
                    "addressDetail": "中南大学",
                    "addressZip": "410000",
                    "createTime": "2022年08月12日 09:19:54",
                    "updateTime": "2022年08月12日 09:20:00"
                },
                "orderItemVOList": [
                    {
                        "id": 13,
                        "productId": 2,
                        "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                        "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                        "currentPrice": 1499.00,
                        "quantity": 20,
                        "totalPrice": 29980.00
                    },
                    {
                        "id": 14,
                        "productId": 3,
                        "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                        "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                        "currentPrice": 2322.00,
                        "quantity": 30,
                        "totalPrice": 69660.00
                    },
                    {
                        "id": 15,
                        "productId": 4,
                        "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 72.00,
                        "quantity": 40,
                        "totalPrice": 2880.00
                    },
                    {
                        "id": 16,
                        "productId": 5,
                        "productName": "百事可乐 Pepsi 汽水A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 45.90,
                        "quantity": 50,
                        "totalPrice": 2295.00
                    },
                    {
                        "id": 17,
                        "productId": 2,
                        "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                        "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                        "currentPrice": 1499.00,
                        "quantity": 2,
                        "totalPrice": 2998.00
                    },
                    {
                        "id": 18,
                        "productId": 3,
                        "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                        "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                        "currentPrice": 2322.00,
                        "quantity": 3,
                        "totalPrice": 6966.00
                    },
                    {
                        "id": 19,
                        "productId": 4,
                        "productName": "日本原装进口 北海道白色恋人 白巧克力曲奇夹心饼干 12枚伴手礼盒装132g 白い恋人七夕情人节礼物A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 72.00,
                        "quantity": 4,
                        "totalPrice": 288.00
                    },
                    {
                        "id": 20,
                        "productId": 2,
                        "productName": "小米电视EA55 2022款 55英寸 金属全面屏 远场语音 逐台校准4K超高清智能教育电视机L55M7-EA",
                        "productImage": "ac3e571d-13ce-4fad-89e8-c92c2eccf536.jpeg",
                        "currentPrice": 1499.00,
                        "quantity": 5,
                        "totalPrice": 7495.00
                    },
                    {
                        "id": 21,
                        "productId": 3,
                        "productName": "Samsonite新秀丽2022年新款大容量旅行箱拉杆箱 环保内里登机箱 个性DIY行李箱 HG0 HG0-芥末黄 28英寸A",
                        "productImage": "0093f5d3-bdb4-4fb0-bec5-5465dfd26363.jpeg",
                        "currentPrice": 2322.00,
                        "quantity": 5,
                        "totalPrice": 11610.00
                    },
                    {
                        "id": 22,
                        "productId": 5,
                        "productName": "百事可乐 Pepsi 汽水A",
                        "productImage": "173335a4-5dce-4afd-9f18-a10623724c4e.jpeg",
                        "currentPrice": 45.90,
                        "quantity": 5,
                        "totalPrice": 229.50
                    }
                ],
                "imageServer": "XXX"
            }
        ],
        "total": 3,
        "size": 2,
        "current": 1,
        "orders": [],
        "optimizeCountSql": true,
        "searchCount": true,
        "countId": null,
        "maxLimit": null,
        "pages": 2
    }
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
或
{
    "code": 1,
    "message": "获取订单列表失败"
}
```

### 5. 取消订单

#### Request

- Method: **POST**
- URL: `/order/cancel`
- Parameters:

```json
orderNo
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS"
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
或
{
    "code": 1,
    "message": "订单不存在"
}
或
{
    "code": 1,
    "message": "订单不是为支付状态，不能取消"
}
或
{
    "code": 1,
    "message": "取消订单失败"
}
```