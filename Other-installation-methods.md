PrivateBin has been packaged as an easy to install application on the following platforms.

## Cloud Providers

Several cloud providers offer one-click-installations for PrivateBin in their Marketplaces:

* [alwaysdata](https://www.alwaysdata.com/en/marketplace/privatebin/)
* [Cloudron](https://www.cloudron.io/button/info.privatebin.cloudronapp.html) ([source](https://git.cloudron.io/cloudron/privatebin-app))
* [Yunohost](https://yunohost.org/en/app_privatebin) ([source](https://github.com/YunoHost-Apps/privatebin_ynh))

## Docker

PrivateBin can be installed from the [Docker hub](https://hub.docker.com/r/privatebin/nginx-fpm-alpine/). There are also [images provided by third-parties](https://github.com/PrivateBin/PrivateBin/wiki/Docker#third-party-maintained-docker-images).

## Kubernetes

PrivateBin can be installed from a [Helm chart](https://privatebin.github.io/helm-chart/). There is also a [deployment example](https://github.com/PrivateBin/docker-nginx-fpm-alpine/blob/master/README.md#kubernetes-deployment) that can be adapted to your K8s persistent volume option.

## openSUSE

PrivateBin can be installed as an RPM from the [Open Build Service](https://build.opensuse.org/package/show/home:gladiac:apps/privatebin). It has been designed to run with php-fpm and is apparmor protected.

## Red Hat / CentOS / Fedora / AlmaLinux / Rocky / Oracle / Amazon Linux

While no dedicated RPM has been created yet, there is a [guide on how to handle the installation](https://github.com/PrivateBin/PrivateBin/wiki/Installation-on-Red-Hat-with-SELinux), particularly addressing how to set up the SElinux contexts correctly.

## NixOS

There's a proper module support in NixOS. For up-to-date info about available options, please visit [the official options search](https://search.nixos.org/options?query=services.privatebin). Simple configuration would look somewhat like this:
```nix
services.privatebin = {
  enable = true;
  enableNginx = true;
  virtualHost = "privatebin.example.com";
  settings = {
    main.name = "My own PrivateBin running on NixOS.";
  };
};
```
