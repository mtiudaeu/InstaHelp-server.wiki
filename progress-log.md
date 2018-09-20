2018-09-20
-----------------------Dockerfile apprtc--------------------------
``FROM ubuntu:16.04``

``RUN apt-get update &&\``
``apt-get install -y python nodejs npm git wget &&\``
``npm install -g grunt &&\``
``git clone https://github.com/webrtc/apprtc.git &&\``
``npm cache clean -f &&\``
``npm install -g n &&\``
``n stable``
-------------------------------------------------