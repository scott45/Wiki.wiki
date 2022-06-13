<!--- [Give the motivation for the guide, its scope, and its intended audience.] -->

# Introduction 

Gluu Flex is designed to support cloud-native deployments and it is a self-hosted software stack to enable your organization to build a world class digital identity platform to authenticate both people and software. 

With Helm charts available out of the box, Gluu Flex can handle the most demanding requirements for concurrency. Thanks to cloud native auto-scaling and zero downtime updates, you can build a robust, multi-datacenter topology. You can take advantage of new cloud databases like Amazon Aurora and Google Spanner. 

This guide focuses on setting-up (installation and configuration) of the Gluu Flex using Rancher on Suse (Linux in general).  This guide also covers details on securing a web application using Gluu Flex. To secure a web application, this guide uses the mod_auth_openidc Apache module to add Relying Party (RP) functionality to existing Apache reverse proxy. RP implements authentication flows from OpenID Connect specification.   

## Motivation 

The motivation behind this guide is to prepare detailed instructions for easy setup and understanding Gluu Flex. Following these instructions will quickly set up the environment and use it to secure a web application. 

## Audience 

This guide is intended as a quick start guide for the new users, it will help with easy setup and configuration of Gluu Flex on Rancher. This guide also covers securing a web application by using Gluu Flex which is an OpenID Connect Provider (OP). 

<!--- [Provide an overview of the minimum viable architecture with hints or guidance for upscaling to fully-supported, enterprise deployment.  Include relevant images.] -->

## Prerequisites for Installation 

- Rancher already setup and a cluster provisioned. Follow [this link](https://rancher.com/docs/rancher/v2.6/en/installation/install-rancher-on-k8s/) to install rancher 

## Summary of steps:

1. Access the Rancher UI and Logging in.
  
2. You'll see the Rancher home page with a list of existing clusters. By default, the name of the newly created cluster would be `local`. Navigate to that cluster to go to the dashboard.

### Installing Charts.

3. From the top-left menu expand `Apps` and click `charts`.

4. [OPTIONAL; IF USING SQL] To install a quick setup with `MySQl` as the backend, you need to either provide the connection parameters to a fresh setup or follow the below instructions for a test setup :

    - Since Rancher UI currently doesn't have a `MySQL` chart. Hence, we will install it manually.
    - Open a kubectl shell from the top right navigationl menue `>_`. 
    - Run `helm repo add bitnami https://charts.bitnami.com/bitnami`
    - Run `helm repo update`
    - Run `kubectl create ns gluu`
    - Pass in a custom password for the database. Here we used `Test1234#`. The admin user will be left as `root`. Notice we are installing in the `gluu` namespace. Run `helm install my-release --set auth.rootPassword=Test1234#,auth.database=jans bitnami/mysql -n gluu`
    - Once mysql is up and running. Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - only change `SQL database host uri` to `my-release-mysql.gluu.svc.cluster.local`, `SQL database username` to `root` and `SQL password` to the password you chose when you installed mysql. For us that would be `Test1234#`.
    - Click on the next section labeled `NGINX` and enable all the endpoints.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes. 
    - You may also customize the settings for the Flex installation like. Specifically `Optional Services` from where you can enable different services like ClientApi and Jackrabbit.
    - Click on `Install` on the bottom right of the window

5. [OPTIONAL; IF USING OPENDJ]:
    - Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window. Note that to install the app into a new namespace enter it's name in the Namespace field and select it.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - Change the `Gluu Persistence backend` to `ldap` and `Enable installation of OpenDJ`.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes.
    - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
    - Click on `Install` on the bottom right of the window

### Accessing the Setup.

6. NOTE: To enable `Casa` and `Admin Ui` after having deployed the first time, go to the rancher UI -> Apps -> Search for the gluu chart -> Upgrade -> Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes and click Update.

7. In order to access the setup from a browser or another VM, the ip of the SUSE vm need to get mapped inside `/etc/hosts` with the domain chosen for gluu. 
    - Go to the browser, open and log in to `https://demoexample.gluu.org` if it's the domain you used in the setup.
    - Try accessing some gluus endpoints like `https://demoexample.gluu.org/.well-known/openid-configuration`

<!--- [Demonstrate a key functionality (include console commands or focused screenshots).  Be detailed enough for reader to follow the steps.] -->

# Demonstration 

<!--- [Restate the motivation, summarize what was covered, suggest next steps.] -->

# Summary 
