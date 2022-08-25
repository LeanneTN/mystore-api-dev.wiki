### 1. 新增地址

#### Request

- Method: **POST**
- URL: `/address/add`
- Parameters:

```json
{
    "addressName": "a",
    "addressPhone": "a",
    "addressMobile": "a",
    "addressProvince": "a",
    "addressCity": "a",
    "addressDistrict": "a",
    "addressDetail": "a",
    "addressZip": "a"
}
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "id": 35,
        "userId": 1205530629,
        "addressName": "a",
        "addressPhone": "a",
        "addressMobile": "a",
        "addressProvince": "a",
        "addressCity": "a",
        "addressDistrict": "a",
        "addressDetail": "a",
        "addressZip": "a",
        "createTime": "2022-08-12T13:06:53.954",
        "updateTime": "2022-08-12T13:06:53.954"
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

### 2. 删除地址

#### Request

- Method: **POST**
- URL: `/address/delete`
- Parameters:

```json
addressId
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
```

### 3. 修改地址

#### Request

- Method: **POST**
- URL: `/address/update`
- Parameters:
  注意修改地址的json中需要id

```json
{
    "id":35,
    "addressName": "a",
    "addressPhone": "b",
    "addressMobile": "a",
    "addressProvince": "a",
    "addressCity": "a",
    "addressDistrict": "a",
    "addressDetail": "a",
    "addressZip": "a"
}
```

#### Response

- success         

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "id": 35,
        "userId": null,
        "addressName": "a",
        "addressPhone": "b",
        "addressMobile": "a",
        "addressProvince": "a",
        "addressCity": "a",
        "addressDistrict": "a",
        "addressDetail": "a",
        "addressZip": "a",
        "createTime": null,
        "updateTime": null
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

### 4. 查询单个地址信息

#### Request

- Method: **GET**
- URL: `/address/find`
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
        "createTime": "2022-08-12T09:19:54",
        "updateTime": "2022-08-12T09:20:00"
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

### 5. 查询某个用户的所有地址信息

#### Request

- Method: **GET**
- URL: `/address/list`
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
    "data": [
        {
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
            "createTime": "2022-08-01T20:57:49",
            "updateTime": "2022-08-01T20:57:54"
        },
        {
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
            "createTime": "2022-08-12T09:19:54",
            "updateTime": "2022-08-12T09:20:00"
        },
        {
            "id": 35,
            "userId": 1205530629,
            "addressName": "a",
            "addressPhone": "b",
            "addressMobile": "a",
            "addressProvince": "a",
            "addressCity": "a",
            "addressDistrict": "a",
            "addressDetail": "a",
            "addressZip": "a",
            "createTime": "2022-08-12T13:06:54",
            "updateTime": "2022-08-12T13:06:54"
        }
    ]
}
```

- failure 

```json
{
    "code": 11,
    "message": "NEED_LOGIN"
}
```