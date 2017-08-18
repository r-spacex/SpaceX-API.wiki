<div align="center">

![Imgur](http://i.imgur.com/7ReuiPC.png)

### Welcome to the r/SpaceX REST API Docs

<br></br>
**API Usage Documentation**

[Company Info](https://github.com/r-spacex/SpaceX-API/wiki/Company-Info)

[Vehicle Info](https://github.com/r-spacex/SpaceX-API/wiki/Vehicle-Info)

[Launchpad Info](https://github.com/r-spacex/SpaceX-API/wiki/Launchpad-Info)

[Past Launches](https://github.com/r-spacex/SpaceX-API/wiki/Past-Launches)

[Upcoming Launches](https://github.com/r-spacex/SpaceX-API/wiki/Upcoming-Launches)

[Launches by serial #](https://github.com/r-spacex/SpaceX-API/wiki/Launches-By-Serial)

[Detailed Capsule Info](https://github.com/r-spacex/SpaceX-API/wiki/Capsule-Detail)

[Detailed Core Info](https://github.com/r-spacex/SpaceX-API/wiki/Core-Details)

</div>
<br></br>
<br></br>

## Local Development

### Docker

* Make sure Docker is installed & running
```docker
docker pull jakewmeyer/spacex-api
```
```docker
docker run -p 5000:5000  jakewmeyer/spacex-api
```
```HTTP
http://localhost:5000/v1/
```

### Manual Option

* Clone the repo
* Make sure you have the latest version of [Node.js](https://nodejs.org/en/) installed
* Make sure you have [NPM](https://www.npmjs.com/) installed

* cd into the repo, and run the following. This will install all production + dev dependancies
```bash
npm install
```

* To start the application, run the following
```bash
npm start
```

* The Web server will start on port 5000. Use the following url.
```http
http://localhost:5000/v1/
```

* To run all unit/integration tests
```bash
npm test
```
