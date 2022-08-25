### 1. 添加购物车

#### Request

- Method: **POST**
- URL: `/cart/add`
- Parameters:

```json
productId,quantity
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "cartItemVOList": [
            {
                "id": 127,
                "userId": 1205530629,
                "productId": 1,
                "quantity": 10,
                "checked": 1,
                "productName": "Apple 苹果 iPhone 13 支持移动联通电信 5G手机 双卡双待 粉色 全网通128GB（官方标配) 无赠品",
                "productSubtitle": "现货速发【国行正品，全新未拆封未激活】晒单享好礼！赠20WPD快充头+15W磁吸无线充+壳膜套装！",
                "productPrice": 5469.00,
                "productStock": 9991,
                "productMainImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",
                "productTotalPrice": 54690.00,
                "checkStock": true
            }
        ],
        "cartTotalPrice": 54690.0,
        "allSelected": true,
        "productImageServer": "XXX"
    }
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 2. 更新购物车

#### Request

- Method: **POST**
- URL: `/cart/update`
- Parameters:

```json
productId,quantity
```

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 3. 删除购物车

#### Request

- Method: **POST**
- URL: `/cart/delete`
- Parameters:

```json
productIds
```

说明：如要删除3个商品的购物车，格式为“1,2,3”

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 4. 获取购物车列表

#### Request

- Method: **POST**
- URL: `/cart/list`
- Parameters:

```json
无
```

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 5. 购物车全选

#### Request

- Method: **POST**
- URL: `/cart/set_all_checked`
- Parameters:

```json
无
```

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 6. 购物车全不选

#### Request

- Method: **POST**
- URL: `/cart/set_all_unchecked`
- Parameters:

```json
无
```

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 7. 设置某项购物车选中

#### Request

- Method: **POST**
- URL: `/cart/set_cart_item_checked`
- Parameters:

```json
productId
```

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 8. 设置某项购物车不选中

#### Request

- Method: **POST**
- URL: `/cart/set_cart_item_unchecked`
- Parameters:

```json
productId
```

#### Response

- success         

```json
同上
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```

### 9. 获取购物车总数

#### Request

- Method: **POST**
- URL: `/cart/get_cart_count`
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
    "data": 10
}
```