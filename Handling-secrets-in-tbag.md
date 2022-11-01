We are using tbag at CERN for handling secrets, you can access the service through aiadm. Our hostgroup is escapewp2c.

* If you want to view all the keys/secrets for our hostgroup:
`tbag showkeys --hg escapewp2c`

* If you want to view an specific key/secret:
`tbag show --hg escapewp2c $KEY_NAME`

*  If you want to store a new secret file secret.txt for our hostgroup:
`tbag set --hg escapewp2c $KEY_NAME --file /PATH/TO/SECRET`