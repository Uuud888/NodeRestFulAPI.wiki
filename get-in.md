
## Request description
Name | Require | Value | Description
--- | --- | --- | ---
fn | required | string | ชื่อฟังค์ชั้น
data | required | object | ข้อมูลที่ส่ง
filter | required | object | ชื่อฟิวที่ต้องการหา
dataFilter | required | object | ข้อมูลที่ต้องการหา
### URL
http://localhost:7011/userAPI
### JSON example
```json
{
	"fn": "getUser",
	"data": {
		"filter": ["username","status","account_type"],
		"dataFilter": ["usern",1,[1,2,3]]
	}
}
```

## Response
```json
{
    "status": true,
    "msgInfo": "getUser() is finished",
    "data": [
        {
            "account_id": 11,
            "username": "thana88",
            "password": "23AE809DDACAF96AF0FD78ED04B6A265E05AA257",
            "email": "Chaw",
            "status": 1,
            "account_type": 1,
            "asset_token": "1f8ac7291346a1a0aa7cef3cd76341e0",
            "createAccount": "2018-06-18T10:48:27.000Z",
            "updateAccount": null,
            "user_id": null,
            "code": null,
            "title": null,
            "firstname": null,
            "lastname": null,
            "birthdate": null,
            "address": null,
            "gender": null,
            "phone_no": null,
            "img_path": null,
            "createUser": null,
            "updateUser": null
        }
    ],
    "session": {
        "cookie": {
            "originalMaxAge": null,
            "expires": null,
            "secure": true,
            "httpOnly": true,
            "path": "/"
        }
    }
}
```
### Or error
```json

```