Welcome to the Authentication-Node-Typescript wiki!

Tech Stack : NodeJS + Typescript + postgresql

Task : to verify if the user is authorized with phone number using OTP


Positive test scenarios:
1. Successful otp generation.
2. otp verified.
3. OTP is not modified and no one can see it except the authorized user.
4. Errors are handled and necessary details are provided to user.

Negative test scenarios:
1. Invalid otp.
2. Expired otp.
3. user is trying to get otp repeatedly.
4. Database connectivity failed or unable to get required data from database.
How to implement:
* Generation of otp
1. `router.post('/v1/otp/generate', async (req: Request, res: Response) => {
  const { countryCode, phoneNumber } = req.body;
}`

   `content type: application/json`
   `content-length: 6`
   otp: random 6 digit number (store in table)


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
* response: `res.status(200).json({message:"otp sent successfully"})`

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






