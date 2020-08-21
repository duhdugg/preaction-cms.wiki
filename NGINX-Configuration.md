See the following file: [examples/nginx.conf](https://github.com/duhdugg/preaction-cms/blob/master/examples/nginx.conf).

This file can be used as a starting template for your nginx config.
Note that it does not get into all the specifics of Nginx. For that, you would need to consult the [Nginx documentation](https://nginx.org/en/docs/), and/or your operating system's documentation for Nginx.

* [Arch: Nginx](https://wiki.archlinux.org/index.php/Nginx)
* [Debian: Nginx](https://wiki.debian.org/Nginx)
* [Fedora: Nginx](https://fedoraproject.org/wiki/Nginx)
* [Ubuntu: Install and configure Nginx](https://ubuntu.com/tutorials/install-and-configure-nginx)

You may wish to run Preaction CMS within a subpath on your server. For that, you should consult this file: [examples/nginx-nonempty-root.conf](https://github.com/duhdugg/preaction-cms/blob/master/examples/nginx-nonempty-root.conf)

Reminder: The client for Preaction CMS needs to be re-built if you are serving from a subpath, using `PUBLIC_URL=/cms yarn build`

[Check here for instructions on how to setup HTTPS using Certbot](https://certbot.eff.org/instructions).