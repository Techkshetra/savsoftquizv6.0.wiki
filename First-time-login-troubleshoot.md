We noticed some users reporting admin login issue after installation.
Our team is collecting enough information from different hosts and performing some more tests and try to make installation more easy.
In the meantime we are sharing steps to troubleshoot the login issue.

1) Be sure you added correct database credentials in .env file located in api folder.

2) Check app.baseURL in .env file. It should pointed to root folder of application.

Eample. if your domain is savsoftquiz.org and you installed application in folder quiz and it makes public url savsoftquiz.com/org then write baseUrl path https://savsoftquiz.org/quiz/ (slash in end) 
api and application folders inside quiz folder.

`Note: in example url change your domain and installation folder (we used it as https://savsoftquiz.org/quiz for reference )`

3) Go to application/dist/js/ and edit custom.js file
There are two variables you need to update.
var api_base_url="https://savsoftquiz.org/quiz/api/public/";
var api_site_url="https://savsoftquiz.org/quiz/api/public/index.php/";

api_base_url should be pointed to api/public/ folder and api_site_url should be api/public/inde.php file.

If above steps are corrected then type api login url in browser and check it is accessible.
Api login url is  https://savsoftquiz.org/quiz/api/public/index.php/login 
if everything fine then this url return you json code like 
`{"status":"failed","message":"Password missing"}`

If you got any error (500) then check index.php (api/public/index.php) file permission (required 644) 

If still you are not accessible Api login url then check .htaccess file located in location api/public/ 



