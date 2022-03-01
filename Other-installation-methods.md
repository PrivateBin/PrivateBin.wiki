PrivateBin has been packaged as an easy to install application on the following platforms.

## Cloudron

PrivateBin can be installed on Cloudron from the [Cloudron Store](https://cloudron.io/store/index.html)

[![Install](https://cloudron.io/img/button.svg)](https://cloudron.io/button.html?app=info.privatebin.cloudronapp)

The source code for the PrivateBin package can be found [here](https://git.cloudron.io/cloudron/privatebin-app). There is also a demo at https://my.demo.cloudron.io (username: cloudron password: cloudron)

## Docker

PrivateBin can be installed from the [Docker hub](https://hub.docker.com/r/privatebin/nginx-fpm-alpine/). There are also [images provided by third-parties](https://github.com/PrivateBin/PrivateBin/wiki/Docker#third-party-maintained-docker-images).

## Kubernetes

PrivateBin can be installed from a [Helm chart](https://privatebin.github.io/helm-chart/). There is also a [deployment example](https://github.com/PrivateBin/docker-nginx-fpm-alpine/blob/master/README.md#kubernetes-deployment) that can be adapted to your K8s persistent volume option.

## openSUSE

PrivateBin can be installed as an RPM from the [Open Build Service](https://build.opensuse.org/package/show/home:gladiac:apps/privatebin). It has been designed to run with php-fpm and is apparmor protected.

## Red Hat / CentOS

While no dedicated RPM has been created yet, there is a [guide on how to handle the installation](https://github.com/PrivateBin/PrivateBin/wiki/Installation-on-Red-Hat-with-SELinux), particularly addressing how to set up the SElinux contexts correctly.

## On a Cloud Provider

Some hosting platforms provide easy setup, or specific documentation about PrivateBin:

* alwaysdata: [1-click install](https://www.alwaysdata.com/en/marketplace/privatebin/) from Marketplace
