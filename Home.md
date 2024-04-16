Welcome to the Authentication-Node-Typescript wiki!


Task : to verify phone number using OTP


Positive test scenarios:
1. Successful otp generation.
2. otp verified.
3. Invalid request sent(invalid mobile number or country code).
4. OTP is not modified and no one can see it except the authorized user.
5. Errors are handled and necessary details are provided to user.


How to implement: generating otp
*  post /v1/otp/generate
  
request: `{
  "countryCode": "1",
  "phoneNumber": "1234567890"
}`
response: 


* Send otp using twilio
`client.messages.create({`
      `body: `Your OTP is ${otp}`,`
      `from: config.twilio.fromNumber,`
      `to: `+${countryCode}${phoneNumber}`,`
    `});`

* keep track of when the otp needs to be expired
   `createdAt: new Date(Date.now()) (store in table)`
   `expiresAt: createdAt+300000 (store in table)`

* request: `{
  "countryCode": "1",
  "phoneNumber": "1234567890"
}`
* response: 200: {
uuid: "<>",
expiresAt: "",
message: "success"

}
400{
message: "invalid request"
}
500{
message: "check your connection with database"
}

# # ## ### ## # Steps to generate otp
1. Generate a 6 digit otp,create date object on when it was created.
2. Insert to otp table, `<uuid> , mobile_number, country_code, otp, expiresAt, createdOn.
3. Return response uuid and expiresAt.

Negative test scenarios:
1. Invalid otp.
2. Expired otp.
3. user is trying to get otp repeatedly.
4. Database connectivity failed or unable to insert data to database.

How to implement regenerating otp

* get v1/otp/regerate/{uuid}
request : ``

### ## # # Steps to regenerate otp

 
if failed to enter the proper otp:  `res.status(400).json({ message: 'OTP sent not sent' });`

`if (currentTime > otpExpirationTime) {`
      `return res.status(400).json({ status: 'error', message: 'OTP has expired' });`
    `}`
   - if session expired give option to regerate
   - if session is not expired disable the regenerate option

* 2.regenerate: get request
              v1/otp/regerate/{uuid}
`newCreatedAt`
- update createdAt: `userInfo.createdAt= new Date();
                    userInfo.save();
`
* send otp with same steps



database part
* create table
`CREATE TABLE userInfo(`
   `uid VARCHAR,contact_num NUMBER NOT NULL,`
   `country_code VARCHAR`
`expiresAt date`

 `=`
  `PRIMARY KEY (uid)`
`); `

* to insert: `await authenticationDetails.create({
      countryCode,
      phoneNumber,
      expiresAt,
      otp,
      uId
    });`






