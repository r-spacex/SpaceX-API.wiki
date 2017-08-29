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
