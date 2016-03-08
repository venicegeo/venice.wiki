# Client

## Description

The Client (aka Swiss Army Knife or SAK for short) is a UI front end for testing Piazza services.

SAK will be used by developers as an easy way to test the functionality of the services.

## Running SAK locally

### Requirements

* Code checked out from https://github.com/venicegeo/pzclient-sak.git
* Nginx 1.8.1

### Steps

1. Copy pzclient-sak/conf/nginx.conf to nginx-1.8.1/conf
1. Modify nginx.conf to point root to your local copy of the repos /public directory
1. From a command line run `start nginx.exe`
1. Go to http://localhost

## Design

SAK uses AngularJS and Bootstrap to create a simple UI for accessing REST endpoints exposed through Piazza services.

### UI mockups

![](https://github.com/venicegeo/venice/blob/master/docs/img/sak-tree-branches.png)