### Threading (-t)

Set the threading level. 4 by default.

`$ cansina.py -u <target> -p <payload> -t <n_threads>`

### Delay between requests (-T)

Set a delay between requests. Time is set in float format. For example: 1.25 seconds

`$ cansina.py -u <target> -p <payload> -T 1.25`

### User agent (-a)

Set an alternative User-Agent string.

`$ cansina.py -u <target> -p <payload> -a <user_agent_string>`

### Proxy (-P)

Set a proxy.

`$ cansina.py -u <target> -p <payload> -Phttp://127.0.0.1:8080`

### Basic authentication (-A)

Manages basic authentication.

`$ cansina.py -u <target> -p <payload> -A<user:password>`

### HEAD requests (-H)

Make requests using HEAD HTTP method. Be aware size and content filtering and possibly other options won't work.

`$ cansina.py -u <target> -p <payload> -H`

### Cookies (-C)

A set of cookies will be send in the requests. User the provided format: key:value,key:value,...

`$ cansina.py -u <target> -p <payload> -C "JSESSIONID:blablabla,admin=1"

### Persistent connections (--persist)

All requests will be made with persistent connections. CAUTION: this is so, so much faster, but the server may experience a high load.

`$ cansina.py -u <target> -p <payload> --persist`

