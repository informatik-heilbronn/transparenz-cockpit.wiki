### A compilation of known Errors and bugs that might pop up while using this project
* **Template for new Errors**

_Description_:

_Reason_:

_Potential Fixes_:

_Status_:


***



*  **Building the frontend fails, if backend is not running**

_Description_: 

Building the Frontend using `npm run build` will fail unless the Backend is currently running.
![image](https://user-images.githubusercontent.com/102488614/165817243-020a1305-e8ee-4ffa-8b40-82035e429eb1.png)


_Reason_: 

Some API calls happen during the build time, which causes the build to fail. These calls most likely happen in Methods `getStaticProps` or `getStaticPaths`. The methods get called in multiple Components and are in part dependent on other Methods

_Potential Fixes_:  

StackOverflow: https://stackoverflow.com/questions/66202840/fetch-error-when-building-next-js-static-website-in-production

_Status_: Not fixed


