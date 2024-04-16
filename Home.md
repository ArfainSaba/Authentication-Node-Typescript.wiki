Welcome to the Authentication-Node-Typescript wiki!


Task : to verify phone number using OTP


Positive test scenarios:
1. Successful otp generation.
2. otp verified.
3. OTP is not modified and no one can see it except the authorized user.
4. Errors are handled and necessary details are provided to user.


How to implement: generating otp
*  post /v1/otp/generate

* request: `{
  "countryCode": "1",
  "phoneNumber": "1234567890"
}`

* response: 200: `{`
`uuid: "<>",`
`expiresAt: "",`
`message: "success"`

`}`

400`{`
`message: "invalid request"`
`}`

500`{`
`message: "check your connection with database"`
`}`

### ## # # Steps to generate otp
1. Generate a 6 digit otp,create date object on when it was created.
2. Insert to otp table, `<uuid> , mobile_number, country_code, otp, expiresAt, createdOn.
3. Return response uuid and expiresAt.

Negative test scenarios:
1. Invalid otp.
2. Expired otp.
3. user is trying to get otp repeatedly.
4. Database connectivity failed or unable to insert data to database.
5. Invalid request sent(invalid mobile number or country code).

How to implement regenerating otp

positive test scenarios:
1. Fetch data successfully.
2. Errors handled and proper details displayed to user.

* get v1/otp/regerate/{uuid}
request : `{}`

response:
200`{`
`countryCode:"",`
`phoneNumber:"",`
`createdAt:"",`
`expiresAt:"",`
`uuid:""`
`}`

400`{`
`message: "invalid id"`
`}`

500 `{`
`message: "unable to get data"`
`}`


### ## # # Steps to regenerate otp
1. Get the data from database.
2. verify the expiresAt and send new otp.
3. send otp to the user.

Negative test scenarios:
1. Too many trials by user.
2. invalid otp entered.
3. error in getting data from the database.


database part
* create table
`CREATE TABLE otpDetails(`
   `uid uuid,contact_num NUMBER NOT NULL,`
   `countryCode VARCHAR`, `createdAt date`,
`expiresAt date`

 `=`
  `PRIMARY KEY (uid)`
`); `

* to insert: `INSERT INTO otpDetails(uid,contact_num,countryCode,expiresAt,createdAt) VALUES(uuid,4787938081, +91,2024-04-16-17-45-33,2024-04-16-17-50-33) `








