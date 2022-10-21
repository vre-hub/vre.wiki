How change the main Rucio DB password:
1. Go to the [Oracle CERN Resources](https://resources.web.cern.ch/resources/Manage/Oracle/Resources.aspx). You will be able to see the resources if you are the owner. Current owner: @egazzarr
2. Select the DB, in this case is 'ewp2_rucio on pdbr' and press the 'Change password' button.
3. Access tbag (From aiadm) and modify the password value in both secrets `ewp2c_oracle_db_password` and `ewp2c_oracle_db_url-pdbr`.
4. Change the password value on the different secrets we are pointing to the DB on the cluster:
* `db-secret` - Namespace rucio
* `db-config` - Namespace crons
* `db-config` - Namespace default

Remember that the secret is base64 encoded. Decode the secret, replace the pwd with the new value and encode it again. You can either edit the secret directly from the cluster (Using k9s or kubectl) or download and reapply it (Using kubectl).

This documentation is for the main Rucio DB (Oracle DB). In case you want to manage any of the databases we have under the DBOD service access the [DBOD page](https://dbod.web.cern.ch/pages/dashboard) and modify the relevant secrets.






