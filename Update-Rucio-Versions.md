Follow this documentation aiming to upgrade the version of any of the Rucio components: _Server, Daemons, UI._

In order to apply changes it is necessary to stop and restart the services. It is a good practice to notify to the users that the services will not be available during the upgrade, specifying the day and -if it is possible to define- the time of the maintenance.

For steps 2 and 3 you can check this [example](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/commit/2bc396381250758704627bd51a878e5a5fff9b6b).


## MINOR UPGRADE
1. **Check the status of the current sessions:** Go to [CERN SESSION MANAGER](https://apex-sso.cern.ch/pls/htmldb_pdb/f?p=100:7:14876020682007). Username=='ewp2c_rucio', Password: check tbag, Database=='PDBR'. Once you access to the service you will be able to see all the current sessions.

2. **Stop the services:** Change all Replicas values to 0 to hold everything of the [production yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/tree/master/escape/rucio/releases/production) files _(server.yaml / daemons.yml / ui.yml)_ and commit to make flux propagate the changes to the cluster. As we will need to change the Replicas values to the previous ones in order to restart the services, it is a good practice to create a temporary file and copy all the values for the replicas values.

3. **Change rucio and helm chart versions:** We will now change the versions of the rucio and helm charts for each of the services we want to upgrade _(server / deamons / ui)_. 
    * Once we have confirmed which [Rucio version](http://rucio.cern.ch/documentation/release-notes/) we want, we will confirm the tag of the _**rucio image**_ in the [Rucio Docker Hub](https://hub.docker.com/r/rucio). Check the tags in [rucio/rucio-server](https://hub.docker.com/r/rucio/rucio-server), [/rucio/rucio-daemons](https://hub.docker.com/r/rucio/rucio-daemons) and [/rucio/rucio-ui](https://hub.docker.com/r/rucio/rucio-ui), and modify the image tag in the corresponding yaml file.
    * For the _**helm charts**_ you should check the [helm-charts/index.yaml](http://rucio.cern.ch/helm-charts/index.yaml) versions. This yaml file has 3 different entries: _rucio-daemons, rucio-ui_ and _rucio-daemons_. Check the version of all the different services you want to upgrade and modify the chart version in the corresponding yaml file. The helm charts versions are not always matching the Rucio version. For example, if we are looking for upgrading to version 1.29.5, maybe we have a helm chart version==1.29.5 for the daemons, but maybe the latest one for the server is 1.29.3. That is fine, just grab the one matching your Rucio tag or the latest one yo find in the helm charts index yaml file.
   * Commit with the new tags and versions to make flux propagate the changes to the cluster.
   * If you want also to stop the jupyterhub service, just comment out all the [jupyterhub yaml](https://gitlab.cern.ch/escape-wp2/flux-rucio/-/blob/master/escape/jupyterhub/releases/jupyterhub.yaml) file.

4. **Check the status of the current sessions:** Refresh the CERN SESSION MANAGER page and verifies that no session is present. If there's any dbeaver session up it's fine, as there is no relationship between the software and the upgrade.

5. **Restart server and UI services:** Restart the  _server_ and _UI_ setting the replicas to the previous values. It is possible to verify the version on the top-right side corner at the [Rucio UI](https://escape-rucio-webui.cern.ch/).

6. **Restart daemon service:** The last step then is to push the _deamons_ with the previous replicas values.