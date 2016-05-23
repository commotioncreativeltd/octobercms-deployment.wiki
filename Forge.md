## Add client credentials and create new server

You can manage multiple provider accounts in Forge which is great. I add all my client accounts so I can launch a fully configured EC2 instance then firm up the security in a later step.

1. Log into [Forge](https://forge.laravel.com/auth/login)
2. Go to _My Account > Server Providers_
3. Select _Amazon_ and enter your _Client Name_ and the _Key_ and _Secret_ obtained earlier from the _forge_ IAM user from AWS
4. Once happy click _Save_
5. Head on back to the main dashboard and spin up a new server, making sure to select your newly created client from the dropdown list
6. Below are the naming conventions and settings I use for a new server (in most case I utilise AWS free tier)

* Name: commotion-creative (client name in a slugable format)
* Server Size: 1 GiB RAM - 1 vCPU - $0.013 / Hour - $10 / Month
* Region: Ireland
* Database Name (Optional): commotioncreative (client name all lower case and no spaces)
* (   ) Provision As Load Balancer
* (   ) Install HHVM & Hack
* ( - ) Install MariaDB 10.1

7. Once happy click _Create Server_

This process can sometimes take 30 minutes (usually about 10) so start playing [Clash of Clans](https://clashofclans.com/)! Once complete Forge will email you you're server details. Be sure to make a note of the following:

1. Username
2. Sudo Password
3. Database Username
4. Database Password

Once the details are securely saved I like to delete the email.

## Update Forge server meta information

With the newly associated Elastic IP we need to tell Forge about this change:

1. Go to the Forge dashboard and select the client server from the list (click the pencil icon)
2. go to the _Meta_ tab, update the IP address to the newly created Elastic IP and click _Update Metadata_
3. Head back to the Forge Dashboard and click the refresh button on the new client server
4. This should return _Successful_, if not start to panic!

## Setup SSH keys to the server

1. _Forge Dashboard > Edit client server > SSH Keys_
2. Enter a name i.e _commotion-mat-macbook_
3. copy your public SSH key. An easy way to get this I find is to open the file in something like _Sublime_. Example command: _sublime ~/.ssh/id_rsa.pub_
4. click _Add Key_

## Setup new domain

1. _Forge Dashboard > Edit client server > Sites_
2. delete the default site
3. add a new domain with the following details
4. Root Domain: _clientname.hostcommotion.net_
5. Directory (Optional): _public_
6. (   ) Allow Wildcard Sub-Domains
7. click _Add Site_

This will take a second or two to install so with this time be sure to setup the DNS A record to point to the above IP and domain