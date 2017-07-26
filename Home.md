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
* Clone repo
* Make sure Docker is installed & running
```docker
docker pull jakewmeyer/spacex-api
```
```docker
docker run -p 9292:9292  jakewmeyer/spacex-api
```
```HTTP
http://localhost:9292/v1/
```

### Manual Option

* Clone the repo
* Make sure you have Ruby 2.x or greater installed
* Make sure you have bundler installed
```ruby
gem install bundler
```
* cd into the repo, and run the following. This will install all the gems required for the program to run
```bash
bundle install
```

* To start the web server, run the following
```bash
bundle exec rackup
```
* The Web server will start on port 9292. Use the following url.
```http
http://localhost:9292/v1/
```
