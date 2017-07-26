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
* The web server will only allow connections with an api subdomain. To set localhost with an api subdomain, run the following
```bash
vim /etc/hosts
```
and add the following under localhost
```bash
127.0.0.1   api.example.com
```
* cd into repo and run:
```docker
docker pull jakewmeyer/spacex-api
```
* After this builds, you can run with:
```docker
docker run -h localhost -p 8080:8080 jakewmeyer/spacex-api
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

* The web server will only allow connections with an api subdomain. To set localhost with an api subdomain, run the following
```bash
vim /etc/hosts
```
and add the following under localhost
```bash
127.0.0.1   api.example.com
```

* To start the web server, run the following
```bash
bundle exec rackup
```
* The Web server will start on port 9292. Use the following url.
```http
http://api.example.com:9292
```
