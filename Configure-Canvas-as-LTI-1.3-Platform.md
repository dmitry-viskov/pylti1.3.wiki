1. Canvas was installed locally in Docker using default manual:

https://github.com/instructure/canvas-lms/wiki/Quick-Start#automated-setup

2. Enable LTI 1.3 in “Settings / Feature Options” (in the new test org):

![](https://github.com/dmitry-viskov/pylti1.3/blob/master/examples/canvas-lms/001.png)

3. Go to the “Developer Keys” section and create new LTI Key:

![](https://github.com/dmitry-viskov/pylti1.3/blob/master/examples/canvas-lms/002.png)
 
**Redirect URIs**: http://127.0.0.1:9001/launch/  
**Target Link URI**: http://127.0.0.1:9001/launch/  
**OpenID Connect Initiation Url**: http://127.0.0.1:9001/login/  
**JWK Method**: Public JWK (use this value: https://github.com/dmitry-viskov/pylti1.3/blob/master/examples/configs/public.jwk.json)  
**LTI Advantage Services**: Enable all toggles  

![](https://github.com/dmitry-viskov/pylti1.3/blob/master/examples/canvas-lms/003.png)

4. Change “State” from OFF to ON for the new created key

5. Create new External App: “Settings -> Apps -> +App”  
Choose “Configuration Type: by ClientID”  
Insert “ClientID” from the created Key (value from Details column)

![](https://github.com/dmitry-viskov/pylti1.3/blob/master/examples/canvas-lms/009.png)