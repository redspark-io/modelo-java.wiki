## Docker

###Installation:

[Link to Installation Section](https://www.docker.com/)

####* Mac OSX
[Link to Installation Section on Mac](https://docs.docker.com/installation/mac/)

Run this once after install docker in your console to add the hostname "http://docker" to you hosts:
```
IP=$(boot2docker ssh ip addr show eth1 |sed -nEe 's/^[ \t]*inet[ \t]*([0-9.]+)\/.*$/\1/p'); sudo bash -c "echo '' >> /etc/hosts; echo $IP docker >> /etc/hosts"
````

### Fig
[Link to Installation Section](http://www.fig.sh/install.html)