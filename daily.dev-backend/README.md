# daily.dev
if it's the first time you want run the projec build and run it with 
docker-compose up -d --build

Run all the project with docker using
docker compose up -d 

All the service will start, if the backend stop after started up
you must re-run it using :
docker run -p 8000:8000 backend

To close and remove all dock use :
docker-compose down -v

To receive the OTP code pas mail dont forget to replace the 
NODEMAILER_PASS and the NODEMAILER_USER by your own google app
credentials 


