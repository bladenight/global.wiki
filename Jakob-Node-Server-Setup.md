# How to setup Jakob's node.js Server

## Introduction

This guide should give you a short overview of how to setup the node.js Server (the one that has been used as backend for Jakob's "BladeGuard Tracker" since 2010) on a pretty much bare Debian Base System.

The server should work on other platforms too (pretty much any linux distribution should work, as well as unix-based systems... and in theory it should be possible to get it running on windows too) but debian is the "official" distribution and this description will contain some debian-specific instructions that will need to be adopted.

The "live" server currently runs on Amazon EC2 Linux, which is based on RedHat.

While writing this document, i used an Debian/GNU Linux AMI provided by Amazon Marketplace (see https://aws.amazon.com/marketplace/pp/B00AA27RK4)

## Basic Requirements

* Node.js (v0.6 or later; instructions to install from source are given below)
* MySQL (v5.0 or later recommended)
* an SSL certificate & private key pair (used for https:// encryption; see separate section below)

## Node.js

For node.js a compile-from-source install is recommended. Packages provided by distributions are usually outdated and slow, but they should work as well. feel free to try.

To install on a bare debian system, follow these basic steps:

* become root: `sudo bash` (skip this step if you already are root)
* install node.js dependencies: `aptitude install python build-essential libssl-dev`
* install node.js: (feel free to substitute the current version .tar.gz during this step)
<pre>
cd /usr/src
wget http://nodejs.org/dist/v0.8.16/node-v0.8.16.tar.gz
tar xfz node-v0.8.16.tar.gz
cd node-v0.8.16
./configure && make && make install
</pre>
* get a cup of coffee, previous step will take some time.
* to verify installation, type `node -v` into console. node should answer you with its version number.

## Checking out the server

The server source code is held in a git repository under https://github.com/bladenight/bladeguardserver.

To check it out, you will need to install git itself: `aptitude install git` and then clone it to a directory of your choice: `git clone git@github.com:bladenight/bladeguardserver.git`.

## MySQL

Installation of MySQL server on debian should be pretty straight-forward. just run `aptitude install mysql-server` on your console. The setup will ask you for the root mysql user password. I'd advise you to set one of your choice, but it really is up to you. The server can be configured to use its own user & password.

Once the setup is complete, create the database and set its permissions:

<pre>
mysql
create database bladeguardtracker;
grant select, update, insert, delete on bladeguardtracker.* to user@localhost identified by 'password';
exit
</pre>

The username and password specified in the previous step must match the ones that are configured in the config/db.json file from the repository. please update the file if necessary (but please don't push it to the repository).

The database structure required by the server is provided in the source code. Go to your checkout directory and run `mysql bladeguardtracker < db-structure.sql`.

## Server dependencies

The server depends on a set of libraries (see the file `package.json` in the checkout), so go to your server checkout directory and run:
<pre>
aptitude install libmysqlclient-dev
npm install .
</pre>

## Importing maps

The server currently needs at least one map in its database before it can start. The `addmap.js` script is available in the server checkout directory to import .gpx files right into the server database. Upload a GPX route file to the server and run the script at least once to import one map into the database: `node addmap.js /path/to/gpxfile.gpx`

## SSL

The server uses https as its communication protocol. for that it needs a public key (=certificate) and a corresponding private key to ensure authentication and encryption.

To generate the necessary files (they are *not* provided by the git repository and - since the private key should never be made available publicly - should *never* be added to it) you can use openssl.

Please note that as of now, the BladeGuard Tracker for iPhone will only accept the production key of the live server and reject any other key (yes, even the one you are about to generate). this is due to the fact that the iOS libs will only accept certificates that have been signed by known certificate authorities (which would amount to several hundred dollars) or hard-coded certificates (which is free, but requires the developer to integrate the server certificate directly into the app).

To generate a simple self-signed ssl certificate, change to your server checkout directory and follow these steps (you don't need to alter the config if you keep the directory and file names):

<pre>
cd config
mkdir keys
cd keys
openssl genrsa -out key.pem 1024
openssl req -new -key key.pem -out cert.csr
openssl x509 -req -days 365 -in cert.csr -signkey key.pem -out cert.pem
</pre>

Example answers for the CSR generation step:

<pre>
Country Name (2 letter code) [AU]:DE
State or Province Name (full name) [Some-State]:Bavaria
Locality Name (eg, city) []:Munich
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Green City
Organizational Unit Name (eg, section) []:Blade Night
Common Name (eg, YOUR name) []:server.domain.name
Email Address []:webmaster@domain.name

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
</pre>

## Running the server

The server requires root privileges to run (it needs access to privileged port 443).

To start the server, go to your checkout dir and enter `node server.js`. The server will now start up (and ask you for the private key password, if you enabled password protection in the SSL step).

To keep the server running, run it inside a screen session (`aptitude install screen`) or use some sort of supervisor.

## Simple Server availability test

To see if your installation process was successful, simply point your browser to `https://[your-server-name-or-ip]/bgt/static/demo.html`. After you accepted the untrusted certificate (your browser *should* warn you, at least as long as you use a self-signed, untrusted certificate) you should see a simple web page with a google map of munich. If you made it to this point, the server is up and running, you can now setup your client application.