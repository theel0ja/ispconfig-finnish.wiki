Avaa palvelimesi terminaali (tai käytä SSH-yhteyttä)

Sitten käytä näitä komentoja:

```sh
user@yourserver:~$ cd /usr/local/ispconfig/interface/lib/lang/
user@yourserver:~$ wget http://raw.githubusercontent.com/theel0ja/ispconfig/master/finnish-translation
user@yourserver:~$ cp finnish-translation.txt fi.lng
user@yourserver:~$ rm finnish-translation.txt
```