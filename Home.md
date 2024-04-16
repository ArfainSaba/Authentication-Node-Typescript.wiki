# API's


## OTP Generation API


**Positive test scenarios**:
1. Successful otp generation.
2. otp verified.
3. OTP is not modified and no one can see it except the authorized user.
4. Errors are handled and necessary details are provided to user.


 **post** /v1/otp/generate

 ```
 {
  "countryCode": "1",
  "mobileNumber": "1234567890"
 }
  ```

* response:
200
```
{
id: "<>",
expiresAt: "",
}
```

400
```
{
message: "invalid request"
}
```

500
```
{
message: "something went wrong"
}
```

### ## # # Steps to generate otp
1. Generate a 6 digit otp,create date object on when it was created.
2. `expiresAt = createdOn + duration` (duration is specified and can be modified)
3. Insert to otp table, id , mobileNumber, countryCode, otp, expiresAt, createdOn.
4. Return response id and expiresAt.

**Negative test scenarios:**
1. Database connectivity failed or unable to insert data to database.
2. Invalid request sent(invalid mobile number or country code).

## otp regeration api

**positive test scenarios:**
1. Fetched data successfully.
2. Errors handled and proper details displayed to user.

* **get** v1/otp/regerate/{id}
request : `{}`

response:
200 
```
{
"countryCode":"",
"phoneNumber":"",
"createdAt":"",
"expiresAt":"",
"id":""
}
```


400
```
{
message: "invalid id"
}
```

500 
```
{
message: "unable to get data"
}
```


### ## # # Steps to regenerate otp
1. Get the data from database.
2. verify the expiresAt and send new otp.
3. send otp to the user.

Negative test scenarios:
1. error in getting data from the database.
2. unable to insert data to database.


database part
* create table
`CREATE TABLE OTP_DETAILS(`
   `id uuid,contact_num NUMBER NOT NULL,`
   `countryCode VARCHAR`, `created_at timestamp`,
`expires_at timestamp`
`); `










