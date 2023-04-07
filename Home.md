With Orange ISP during an IP change (without any human being trigger):

With every minute crontab pinging job:

```crontab
* * * * * curl https://lemnoslife.com/ping.php?key=OC3K_KEY
```

```apache
oldIP - - [10/Jan/2023:03:27:01 +0100] "GET /ping.php?key=OC3K_KEY HTTP/1.1" 200 4674 "-" "curl/7.74.0"
newIP - - [10/Jan/2023:03:31:01 +0100] "GET /ping.php?key=OC3K_KEY HTTP/1.1" 200 4675 "-" "curl/7.74.0"
```

So there was at least two minutes without ethernet (without using any switch but using an extension cord).

According to `htop` the `Uptime` is such that between 3:27 and 3:31 the computer was running fine.

As a side note, in a context where my parents are doing something that can shutdown the electricity, they take (without me noticing them, as not being at home) less than 5 minutes to bring back the power.

```
09-01-2023 20:17:01 OC3K
09-01-2023 20:22:01 OC3K
```

Livebox web interface > `System information` > `General` > `Uptime` seems to also be interesting.