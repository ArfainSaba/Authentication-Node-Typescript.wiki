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

## OTP Verification API
### ## # # Steps to verify otp

Positive test scenarios
1. Valid ID.
2. Valid Contact number.
3. Valid Otp.

post v1/otp/verify

```
{
"otp": 792019,
"id": "8499e9de-70dd-4535-813d-f89ee58f4f1b"
}
```

Response : 200
```
{
message: "otp is valid"
}

```
400

```
{
message: "invalid otp entered"
}
```
404
```
{
message: "invalid otp id"
}
```

### ## # # Steps to generate otp
1. Check in otp and id obtained are valid.
2. If any row with particular id exists, procees else throw error.
3. Based on the mobile number and the id find the row from the db and check if both the entered otp and the otp stored in the db are same.
4. If same show "verified".
5. else otp mismatch.

**Negative test scenarios:**
1. Invalid otp id.
2. Invalid otp entered.
3. Database connectivity error.

database part
* create table
`CREATE TABLE OTP_DETAILS(`
   `id uuid,contact_num NUMBER NOT NULL,`
   `countryCode VARCHAR`, `created_at timestamp`,
`expires_at timestamp`
`); `










