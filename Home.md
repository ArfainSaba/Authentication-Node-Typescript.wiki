Welcome to the Authentication-Node-Typescript wiki!

Tech Stack : NodeJS + Typescript + postgresql

Task : to verify if the user is authorized with phone number using OTP

How to implement:
Generation of otp
1. post request: /v1/otp/generate
   body: countrycode: ""
         mobilenumber:""

   content type: application/json
   content-length: 6
   otp: random 6 digit number (store in table)

   createdAt: new Date(Date.now()) (store in table)
   expiresAt: createdAt+300000 (store in table)

   - if session expired give option to regerate
   - if session not exiered disable the regenerate option

2.regenerate: get request
              v1/otp/regerate/{uuid}
               psql.getdata(contact number ,country code)



database part
CREATE EXTENSION IF NOT EXISTS `uuid-ossp'';
CREATE TABLE contacts (
   uuid  DEFAULT gen_random_uuid(),
   contact_num NUMBERNOT NULL,
   country_code VARCHAR

 =
  PRIMARY KEY (contact_id)
); 






