We are using [GitHub Pages](https://docs.github.com/en/pages) for our public repositories. Here's
a brief overview of the structure:

- `aidos.group` is configured as a custom domain:
```
~ % dig aidos.group         

; <<>> DiG 9.20.2 <<>> aidos.group
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 40083
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;aidos.group.                   IN      A

;; ANSWER SECTION:
aidos.group.            3590    IN      A       185.199.108.153
aidos.group.            3590    IN      A       185.199.110.153
aidos.group.            3590    IN      A       185.199.109.153
aidos.group.            3590    IN      A       185.199.111.153

;; Query time: 3 msec
;; SERVER: 192.168.0.254#53(192.168.0.254) (UDP)
;; WHEN: Tue Oct 29 10:16:14 CET 2024
;; MSG SIZE  rcvd: 104
```
- Since `aidos.group` is configured for the repository [`aidos-lab.github.io`](https://github.com/aidos-lab/aidos-lab.github.io), it is
  the authoritative root domain for all our projects (this is a feature, not a bug).
- Hence, as described in the [GitHub pages documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages#using-a-custom-domain-across-multiple-repositories), unless you configured a custom domain yourself for one of your repositories, it will automatically (or automagically!) be available as https://aidos.group/your-repository. This is pretty neat!