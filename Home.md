How to use terco to block ads
=============================

Let's say a website is serving ads from googlesyndication.com and
you want to block them. First, you should get
[terco](https://github.com/soveran/terco#terco) up and running.
Then, you need to create a file in `/etc/resolver` with the domain
name you want to block, and `nameserver 127.0.0.1` as the content.
For example:

```console
$ sudo sh -c 'echo "nameserver 127.0.0.1" > /etc/resolver/googlesyndication.com'
```

Once the DNS cache is flushed for that domain, you will stop seeing
those ads.
