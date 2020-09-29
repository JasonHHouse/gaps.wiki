To build Gaps locally you will need
* Docker

1. Open a terminal
2. Run `docker pull housewrecker/gaps:armhf-latest`
3. Run `docker run -d -p 8484:8484 --name mygaps -v /{localFolder}/gaps:/usr/data housewrecker/gaps:armhf-latest`
4. Open a browser window and navigate to http://localhost:8484