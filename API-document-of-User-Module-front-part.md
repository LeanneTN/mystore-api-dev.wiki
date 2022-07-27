### 1. login

#### Request

- Method: **POST**
- URL: `/user/login`
- Parameters:

```json
username,password
```

#### Response

- success         

```json
{
    "code": 0,
    "data": {
        "id": 2,
        "username": "user1",
        "password": "",
        "email": "user1@csu.edu.cn",
        "phone": "13800138001",
        "question": "question",
        "answer": "answer",
        "role": 1
    },
    "message": "login successfullly"
}
```

- failure

```json
{
    "code": 1,
    "message": "wrong username or password"
}
```

### 2. register

#### Request

- Method: **POST**
- URL: `/user/register`
- Parameters:

```json
username,password,email,phone,question,answer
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
    "code": 1,
    "message": "username is exists"
}
```

### 3. check user's register information if still available

#### Request

- Method: **POST**
- URL: `/user/check_field`
- Parameters:

```json
fieldName, fieldValue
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
    "code": 1,
    "message": "username is exists"
}
```

### 4. get signed in user's information

#### Request

- Method: **POST**
- URL: `/user/get_user_detail`
- Parameters:

```json
none
```

#### Response

- success

```json
{
   "code": 0,
    "data": {
        "id": 2,
        "username": "user1",
        "password": "",
        "email": "user1@csu.edu.cn",
        "phone": "13800138001",
        "question": "question",
        "answer": "answer",
        "role": 1
    }
}
```

- failure

```json
{
    "code": 1,
    "message": "user doesn't login"
}
```

### 5. forget password

#### Request

- Method: **POST**
- URL: `/user/get_forget_question`
- Parameters:

```json
username
```

#### Response

- success

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": "a"
}
```

- failure

```json
{
    "code": 1,
    "message": "username is not exist or forget password didn't be set"
}
```

### 6. submit answer of forget password question

#### Request

- Method: **POST**
- URL: `/user/check_forget_answer`
- Parameters:

```json
username, question, answer
```

#### Response

- success

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": "055dab78-7664-44a6-ac2a-29205c934db3"
}
```

- failure

```json
{
    "code": 1,
    "message": "wrong anwser"
}
```

### 7. reset password through forget password question

#### Request

- Method: **POST**
- URL: `/user/reset_forget_password`
- Parameters:

```json
username, newPassword, forgetToken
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
    "code": 1,
    "message": "token is not exists or out of date"
}
```

### 8. reset password when signed in

#### Request

- Method: **POST**
- URL: `/user/reset_password`
- Parameters:

```json
oldPassword, newPassword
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
    "code": 1,
    "message": "reset password failed"
}
```

### 9. change information

#### Request

- Method: **POST**
- URL: `/user/update_user_info`
- Parameters:

```json
username,password,email,phone,question,answer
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
    "code": 1,
    "message": "failed change personal information"
}
```

### 10. exit

#### Request

- Method: **GET**
- URL: `/user/logout`
- Parameters:

```json
无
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
    "code": 1,
    "message": "Internal server error"
}
```