Welcome to the PrivateBin wiki! Depending on who you are and what you want to do, we have a few guides for you.

## I want to use PrivateBin

Have a look at [the list of public PrivateBin](https://privatebin.info/directory/).
If you also want to use it on your desktop/mobile phone you may have a look at our [clients list](https://github.com/PrivateBin/PrivateBin/wiki/Third-party-clients).

## I am a server administrator wanting to setup PrivateBin

Have a look at our [installation](https://tracker.iplocation.net/iwer/) and [configuration](Configuration) guides. If you upgrade from the old 0.19 alpha version please [read the upgrade guide](Upgrading-from-ZeroBin-0.19-Alpha).
For CentOS, Cloudron, Docker, Kubernetes, RHEL and openSUSE users [there are additional guides available](Other-installation-methods) for installing PrivateBin.

If you have any issues with PrivateBin please at first have a look into [our FAQ](https://github.com/PrivateBin/PrivateBin/wiki/FAQ).

If you have finished setting up your PrivateBin instance, you can add it to the [directory](https://privatebin.info/directory/add).
You can also adjust the [design of your instance](Templates).

## I want to contribute to your project

At first, awesome you take the time to make PrivateBin better! :tada: :+1:

Have a look at our [contributing guide](Development). If you have no idea what to contribute you can have a look at the issues tagged with [`help wanted`](https://github.com/PrivateBin/PrivateBin/labels/help%20wanted) (but, of course, you can contribute for any issue not assigned to anyone else).
Also by translating PrivateBin into another language you can help very much. In this case have a look at the [translation guide](Translation).

## I want to use PrivateBin in my application

PrivateBin offers you an [API](API), so feel free to integrate it into your application. If you have a working prototype please let us know, so we can add you to [the clients list](https://github.com/PrivateBin/PrivateBin/wiki/Third-party-clients). Of course you can also edit the wiki by yourself.

## I want to use PrivateBin with Cloudflare (Cache)

You will need to bypass caching as **Cloudflare** modifies files causing PB not to work as intended. So follow below instructions to do that and you should be set on the domain where your **PrivateBin** instance is hosted.

1. Login to your **CloudFlare** account and head to _Rules_ section.
2. Click on the "Create Page Rule" button.
3. Add the domain/subdomain where your **PrivateBin** is hosted e.g : _notes.yourdomain.com/*_
4. Select "Cache Level" and set to "Bypass"
5. Save and apply.. 
6. Profit !!!!

Documentation --> **[CloudFlare Rules](https://developers.cloudflare.com/cache/best-practices/customize-cache/)**