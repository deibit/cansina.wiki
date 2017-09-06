### Add a specific extension (-e)

Some payloads does not have a particular extension, so you can instruct Cansina to append an extension or a list of extensions if you wish.

`$ cansina.py -u <target> -p <payload> -e php`

`$ cansina.py -u <target> -p <payload> -e asp,aspx,axd`

### Prefixing, infix or postfix content ('*')

This is useful when a URL pattern is observable. Cansina will substitute the '*' with the provided payload. Some sites employ a static scheme, for example: admin_loging.php, admin_panel.php, admin_list.php...

`$ cansina.py -u <target/admin_*> -p <payload>`

### Uppercase all requests (-U)

Just make every payload UPPERCASE.

`$ cansina.py -u <target> -p <payload> -U`

