# **Heroku Deployment Notes**

## **Steps for deploying to Heroku**
### 1. **Login**:
- Login to Heroku through your terminal
### 2. **Prepare the app**:
- Open your app folder in your terminal
### 3. **Deploy the app**:
- heroku create
- git push heroku master
- heroku ps:scale web=1
- heroku open
### 4. **View logs**:
- heroku logs --tail
- stop streaming with control+c


