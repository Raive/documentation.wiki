# Passport
Raive uses PassportJS to handle user registration and authentication, and utilizes the Local and Facebook strategies.

Settings for these are stored in `config/passport`. There are blocks in the User model to handle storing data for both strategies.

# Local Signup/Signin
Local strategy simply takes a user's email and password and stores it locally. Nothing terribly special is needed to be in place to get this working. 

# Facebook Signup/Signin
The Facebook App ID and App Secret are passed as environment variables on Heroku, and are referenced as:
`FACEBOOK_APP_ID`, and `FACEBOOK_APP_SECRET`.

For local development, I believe these values can be grabbed from the Heroku app settings and used in `.bash_profile` or `.zshrc` as:

```bash
export FACEBOOK_APP_ID=facebookappid
export FACEBOOK_APP_SECRET=facebookappsecret
```
In order to utilize this strategy, a Facebook app needs to be created and to have a registered callback URL and redirect URL.