### Recursion (--recursive)

`$ cansina.py -u <target> -p <payload> --recursive`

Cansina will made multiple recursive requests on path components:

hxxp://target/path1/path2/path3/

hxxp://target/path1/path2/

hxxp://target/path1/

hxxp://target/

### Add a specific extension (-e)

Some payloads does not have a particular extension, so you can instruct Cansina to append an extension or a list of extensions if you wish.

`$ cansina.py -u <target> -p <payload> -e php`

`$ cansina.py -u <target> -p <payload> -e asp,aspx,axd`

### Prefixing, infix or postfix content ('***')

This is useful when a URL pattern is observable. Cansina will substitute the '***' with the provided payload. Some sites employ a static scheme, for example: admin_loging.php, admin_panel.php, admin_list.php...

`$ cansina.py -u <target/admin_***> -p <payload>`

### Uppercase all requests (-U)

Just make every payload UPPERCASE.

`$ cansina.py -u <target> -p <payload> -U`

### Parse robots.txt (-R)

Cansina will parse the robots.txt file an use it as a payload if it exists

`$ cansina.py -u <target> -p <payload> -R`

### Content inspection (-c)

Cansina will report to screen if the content is detected in response.

`$ cansina.py -u <target> -p <payload> -c <look_for_this_text>`