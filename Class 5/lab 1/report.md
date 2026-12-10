# vunerability report 

## SYNTHETIC - 1

- ports: ["8000:8000"] makes the container running on 0.0.0.0:8000 which make it available to everyone.
### Evidence of the frontend running on 0.0.0.0:8000
![ScreenShot](./evidence-1.png)

- changing the value attribute of the ports property of the web service makes it run on the loopback now

![SceenShot](./evidence-2.png)



- The user "0" gave root privilege to the container which is bad since any access to that container will automatically get that same level of privilege
- privilege tru is also bad
