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

## GIT

The server source code is held in a git repository under https://github.com/bladenight/bladeguardserver.

To check it out, you will need to install git itself: `aptitude install git` and then clone it to a directory of your choice: `git clone git@github.com:bladenight/bladeguardserver.git`.

## MySQL

Installation of MySQL server on debian should be pretty straight-forward. just run `aptitude install mysql5-server` on your console.

The database structure required by the server is provided in the source code. Go to your checkout directory and run `mysql 

## Running the server

The server requires root privileges to run (it needs access to privileged port 443).

To start the server, go to your checkout dir and enter `node server.js`. The server will now start up (and ask you for the private key password, if you enabled password protection in the SSL step).

To keep the server running, run it inside a screen session (`aptitude install screen`) or use some sort of supervisor.