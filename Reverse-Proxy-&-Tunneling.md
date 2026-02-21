# Reverse Proxy & Tunneling

Recommendations for using a Reverse Proxy, specifically [Pangolin](https://docs.pangolin.net/) (uses Traefik)

## Pangolin

It is recommended you `Bypath Auth` a `Path` with a value of `/carddav/<your account email address>/*`

Example:

<img src="https://github.com/steveredden/KindredCard/wiki/assets/images/pangolin-rec.png"/>

Your CardDAV client contains this unique path and performs Basic Authentication to this endpoint
