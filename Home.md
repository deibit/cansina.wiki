# Usage
## Simple usage
There are two mandatory parameters: '-u' with the target URL and '-p' with the desired payload.

`$ cansina.py -u <target> -p <payload>`

It will start cansina with 4 threads and will ban 404 code responses from GET requests. 

This is a very basic shoot. A previous careful manual inspection is recommended in order to fine tuning arguments and reduce false positives.

## -b Banning response codes

A list of unwanted HTTP Codes may be provided. Cansina will filter those response codes ignoring them.

`$ cansina.py -u target_url -p payload_filename -b 404,400,500`





