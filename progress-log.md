2018-09-20\
-----------------------Dockerfile apprtc--------------------------\
FROM ubuntu:16.04\

RUN apt-get update &&\\\
apt-get install -y python nodejs npm git wget &&\\\
npm install -g grunt &&\\\
npm cache clean -f &&\\\
npm install -g n &&\\\
n stable

sudo docker build -t apprtc .\
sudo docker run -v /tmp/git-apprtc:/srv -p 80:9001 -ti apprtc bash\
git clone https://github.com/muaz-khan/RTCMultiConnection.git \
npm install --production\
node server --port=9001\
-------------------------------------------------\
