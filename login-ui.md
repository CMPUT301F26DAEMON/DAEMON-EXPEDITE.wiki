show buttons to sign up, login or continue as guest 

sign up page: sign up page shoild have  email, phone number, password and confirm pass field, if user creation succeeds, show pageb to modify profile name, and get other details if applicable.  

login page: fileds to enter email (username) and password. to identify device for future, have a token stored on the device which server provides. have a forgot password option, send a password reset link and update db.

subsequent logins: server will verify the token, and if valid, show the home screen directly else show login page

confirm with ta/prof ( persistent login )