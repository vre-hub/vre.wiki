Follow this documentation aiming to upgrade the version of any of the Rucio components: _Server, Daemons, UI._

In order to apply changes it is necessary to stop and restart the services. It is a good practice to notify to the users that the services will not be available during the upgrade, specifying the day and -if it is possible to define- the time of the maintenance.

For steps 2 and 3 you can check this [example](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/commit/2bc396381250758704627bd51a878e5a5fff9b6b).

<br/><br/>
## MINOR UPGRADE
1. **Check the status of the current sessions:** Go to [CERN SESSION MANAGER](https://apex-sso.cern.ch/pls/htmldb_pdb/f?p=100:7:14876020682007). Username=='ewp2c_rucio', Password: check tbag, Database=='PDBR'. Once you access to the service you will be able to see all the current sessions.

2. **Stop the services:** Change all Replicas values to 0 to hold everything of the [production yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/tree/master/escape/rucio/releases/production) files _(server.yaml / daemons.yml / ui.yml)_ and commit to make flux propagate the changes to the cluster. As we will need to change the Replicas values to the previous ones in order to restart the services, it is a good practice to create a temporary file and copy all the values for the replicas values.

3. **Change rucio and helm chart versions:** We will now change the versions of the rucio and helm charts for each of the services we want to upgrade _(server / deamons / ui)_. 
    * Once we have confirmed which [Rucio version](http://rucio.cern.ch/documentation/release-notes/) we want, we will confirm the tag of the _**rucio image**_ in the [Rucio Docker Hub](https://hub.docker.com/r/rucio). Check the tags in [rucio/rucio-server](https://hub.docker.com/r/rucio/rucio-server), [/rucio/rucio-daemons](https://hub.docker.com/r/rucio/rucio-daemons) and [/rucio/rucio-ui](https://hub.docker.com/r/rucio/rucio-ui), and modify the image tag in the corresponding yaml file.
    * For the _**helm charts**_ you should check the [helm-charts/index.yaml](http://rucio.cern.ch/helm-charts/index.yaml) versions. This yaml file has 3 different entries: _rucio-server, rucio-ui_ and _rucio-daemons_. Check the version of all the different services you want to upgrade and modify the chart version in the corresponding yaml file. The helm charts versions are not always matching the Rucio version. For example, if we are looking for upgrading to version 1.29.5, maybe we have a helm chart version==1.29.5 for the daemons, but maybe the latest one for the server is 1.29.3. That is fine, just grab the one matching your Rucio tag or the latest one yo find in the helm charts index yaml file.
   * Commit with the new tags and versions to make flux propagate the changes to the cluster.
   * If you want also to stop the jupyterhub service, just comment out all the [jupyterhub yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/blob/master/escape/jupyterhub/releases/jupyterhub.yaml) file.

4. **Check the status of the current sessions:** Refresh the CERN SESSION MANAGER page and verifies that no session is present. If there's any dbeaver session up it's fine, as there is no relationship between the software and the upgrade.

5. **Restart server and UI services:** Restart the  _server_ and _UI_ setting the replicas to the previous values. It is possible to verify the version on the top-right side corner at the [Rucio UI](https://escape-rucio-webui.cern.ch/).

6. **Restart daemon service:** The last step then is to push the _deamons_ with the previous replicas values.

<br/><br/>
## MAJOR UPGRADE
1. **Check the status of the current sessions:** Go to [CERN SESSION MANAGER](https://apex-sso.cern.ch/pls/htmldb_pdb/f?p=100:7:14876020682007). Username=='ewp2c_rucio', Password: check tbag, Database=='PDBR'. Once you access to the service you will be able to see all the current sessions.

2. **Stop the services:** Change all Replicas values to 0 to hold everything of the [production yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/tree/master/escape/rucio/releases/production) files _(server.yaml / daemons.yml / ui.yml)_ and commit to make flux propagate the changes to the cluster. As we will need to change the Replicas values to the previous ones in order to restart the services, it is a good practice to create a temporary file and copy all the values for the replicas values.

3. **Change rucio and helm chart versions:** We will now change the versions of the rucio and helm charts for each of the services we want to upgrade _(server / deamons / ui)_. 
    * Once we have confirmed which [Rucio version](http://rucio.cern.ch/documentation/release-notes/) we want, we will confirm the tag of the _**rucio image**_ in the [Rucio Docker Hub](https://hub.docker.com/r/rucio). Check the tags in [rucio/rucio-server](https://hub.docker.com/r/rucio/rucio-server), [/rucio/rucio-daemons](https://hub.docker.com/r/rucio/rucio-daemons) and [/rucio/rucio-ui](https://hub.docker.com/r/rucio/rucio-ui), and modify the image tag in the corresponding yaml file.
    * For the _**helm charts**_ you should check the [helm-charts/index.yaml](http://rucio.cern.ch/helm-charts/index.yaml) versions. This yaml file has 3 different entries: _rucio-server, rucio-ui_ and _rucio-daemons_. Check the version of all the different services you want to upgrade and modify the chart version in the corresponding yaml file. The helm charts versions are not always matching the Rucio version. For example, if we are looking for upgrading to version 1.29.5, maybe we have a helm chart version==1.29.5 for the daemons, but maybe the latest one for the server is 1.29.3. That is fine, just grab the one matching your Rucio tag or the latest one yo find in the helm charts index yaml file.
   * Commit with the new tags and versions to make flux propagate the changes to the cluster.
   * If you want also to stop the jupyterhub service, just comment out all the [jupyterhub yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/blob/master/escape/jupyterhub/releases/jupyterhub.yaml) file.

4. **Check the status of the current sessions:** Refresh the CERN SESSION MANAGER page and verifies that no session is present. If there's any dbeaver session up it's fine, as there is no relationship between the software and the upgrade.

5. **Stop the cronjobs:** You can either suspend them from k9s or delete them using kubectl (For example `kubectl delete -f sync-crons.yaml`)

6. **Database: Upgrade the database schema:** Rucio uses Alembic as a database migration tool ([Alembic - Rucio documentation](http://rucio.cern.ch/documentation/database/#upgrading-and-downgrading-the-database-schema)). You need to install Alembic in your environment for the next steps; pip install the alembic tool or use the rucio server environment for development which has everything already preinstalled.

    6.1. Go to Rucio [sql/versions](https://github.com/rucio/rucio/tree/master/lib/rucio/db/sqla/migrate_repo/versions) and select the tag matching the version of the update.

    6.2. There are 2 ways to do an alembic upgrade: 
    * Online - Alembic takes care of doing changes on the db (Specify the url to the config (sql.url)).
    * Offline - Alembic will not touch the db but prints the queries that you need to execute. This is actually the way we are doing it, as we have the "control" on the db; We can check all the queries before manually executing them in the db - This will allow you to detect if there's something that looks weird in the query before executing it, and in case there's an error after executing one of the queries you will be aware of the queries that failed. It is also a good practice to check the changes in advance in the Rucio repository/version notes. Next steps are for Offline method.

    6.3. Once you confirmed that the configuration is correct (Review the [Upgrading and downgrading the database schema](http://rucio.cern.ch/documentation/database/#upgrading-and-downgrading-the-database-schema) Rucio Documentation section), you are ready to run the `alembic upgrade head --sql` command, which will produce SQL statements for the db changes - From version 0 to head. A couple of recommendations:
   * You can use `alembic upgrade head --sql > upgrades.sql`. This will redirect the output to a file and it may be easier to work with it afterwards, as you will be able to for example delete the queries that you already executed.
    * Go to the latest without including all the versions - From current version to head. This will only produce the SQL statements for the db changes that are needed for the transition between the current and the head version. For this you need to know the `ALEMBIC_VERSION` of your current Rucio version: Find this string in the `ALEMBIC_VERSION` db table. Then use the command `alembic upgrade $ALEMBIC_VERSION:head --sql > upgrades.sql`

    6.4. Verify in the output file is starting from the correct `ALEMBIC_VERSION` (version) and then execute the SQL queries. Personal recommendation: I would strongly suggest you to run them one by one, or in small packs. This will reduce a lot the complexity to debug in case something failed as you will know which is the query that didn't work.

    6.5. Verify that the upgrade has been done. For that just use `alembic upgrade $NEW_ALEMBIC_VERSION:head –sql` and confirm that the output is not showing new queries.

7. **Restart server and UI services:** Restart the  _server_ and _UI_ setting the replicas to the previous values. It is possible to verify the version on the top-right side corner at the [Rucio UI](https://escape-rucio-webui.cern.ch/).

8. **Restart daemon service:** Push the _deamons_ with the previous replicas values.

9. **Restart the cronjobs**: The last step is to restart to crons. It is a good practice to change the basetag of the crons. Have in mind that a restart of a suspended cronjob will not pull the new basetag (Step 5).


<br/><br/>
In case you also need to stop the jupyterhub, just comment everything on the [jupyterhub.yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/blob/master/escape/jupyterhub/releases/jupyterhub.yaml) file.
