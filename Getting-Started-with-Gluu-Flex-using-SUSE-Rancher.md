<!--- [Give the motivation for the guide, its scope, and its intended audience.] -->

## Introduction 

Gluu Flex is designed to support cloud-native deployments and it is a self-hosted software stack to enable your organization to build a world class digital identity platform to authenticate both people and software. 

With Helm charts available out of the box, Gluu Flex can handle the most demanding requirements for concurrency. Thanks to cloud native auto-scaling and zero downtime updates, you can build a robust, multi-datacenter topology. You can take advantage of new cloud databases like Amazon Aurora and Google Spanner. 

This guide focuses on the installation and configuration of the Gluu Flex using SUSE Rancher.  

## Motivation 

The motivation behind this guide is to prepare detailed instructions for easy setup and understanding Gluu Flex. 

## Scope 

This guide will cover the Gluu Flex installation using SUSE Rancher.

## Audience 

This guide is intended as a quick start guide for the new users, it will help with easy setup and configuration of Gluu Flex using SUSE Rancher. 

<!--- [Provide an overview of the minimum viable architecture with hints or guidance for upscaling to fully-supported, enterprise deployment.  Include relevant images.] -->

## Technical overview

![gluu-flex-arch](https://user-images.githubusercontent.com/47318409/175854297-f6e191a8-41f7-43fd-a906-e2066b39559a.png)

---

![gluu-flex-building-blocks](https://user-images.githubusercontent.com/47318409/175858209-9bb04bff-4943-4a93-8e3e-ff5c6e059a5a.png)


 
<!--- [Be sure to clearly state prerequisites for this guide.  Reference other documents to provide guidance where possible.  Include any special consideration notes.] -->

## Prerequisites 

<!--- [Provide step-by-step guide (provide console commands or focused screenshots) to installing the components of this solution, assuming the prerequisites are in place.  If it helps clarity, subdivide into sections for each component.] -->

- SUSE Rancher already setup and a cluster provisioned. For this quick start we will use a [single node Kubernetes install in docker with a self-signed certificate](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/single-node-docker/).
- Ingress controller installed on cluster using `nginx ingress controller` chart from Marketplace with option `NodePort` selected for the `Service`
- `OpenEBS` chart installed

## Installation 

**Summary of steps**:

1. [USING MYSQL]:

    To install a quick setup with `MySQl` as the backend, you need to either provide the connection parameters of a fresh setup or follow the below instructions for a test setup :

    - Since SUSE Rancher currently doesn't have a `MySQL` chart. Hence, we will install it manually.
    - Open a kubectl shell from the top right navigation menu `>_`. 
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

2. NOTE: To enable `Casa` and `Admin Ui` after having deployed the first time, go to the SUSE Rancher Dashboard -> Apps -> Installed Apps -> gluu -> Click on the 3 dots on the right, Upgrade -> Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes and click Update.

## Connecting to the Setup.

The running deployment and services of different Gluu Flex components like `casa`, `admin ui`, `scim`, `auth server`, etc can be viewed by navigating through the SUSE Rancher. Go to workloads and see the running pods, Go under service discovery and checkout the ingresses and services. All should be in a healthy and running state. 

3. In order to access the setup from a browser or another VM, we need to change the ingress class annotation from `kubernetes.io/ingress.class: nginx` to `kubernetes.io/ingress.class: public` e.g., for the specific component you want to access publicly in the browser;
    - Navigate to through the SUSE Rancher UI to `Service Discovery` -> `Ingresses`
    - Choose the name of the ingress for a component that points to a certain target / url e.g `gluu-nginx-ingress-fido2-configuration` for fido 
    - Click on the three dots in the top right corner 
    - Click on `Edit Yaml `
    - On line 6, change the `kubernetes.io/ingress.class` annotation value from `nginx` to `public`
    - Click `Save`.

4. The ip of the SUSE vm need to get mapped inside `/etc/hosts` with the domain chosen for gluu, e. if it's the domain you used in the setup is demoexample.gluu.org, 

    ```3.65.27.95 demoexample.gluu.org```

5. Go to the browser and try accessing some Gluu Flex endpoints like `https://demoexample.gluu.org/.well-known/fido2-configuration` that we worked with in this example. You should get a similar response like the one below;

```{"version":"1.1","issuer":"https://demoexample.gluu.org","attestation":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/attestation","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/result"},"assertion":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/assertion","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/result"}}```

Kindly note that you can also access those endpoints via curl command. 

6. You can do the same for every ingress of each component that you want to access publicly from the browser. 

## Server Configuration with the Jans-cli.

jans-cli is a Command Line Interface for Gluu Configuration. It also has menu-driven interface that makes it easier to understand how to use Gluu Server through the Interactive Mode.

Jans-cli calls the [Jans Config API](https://github.com/JanssenProject/jans-config-api) to perform various operations. During Janssen installation, the installer creates a client to use Jans Config API. Jans-cli uses this client to call Jans Config API. The client ID (id) and the encrypted client secret is stored in the config.ini file of jans-cli.

The cli can be installed either locally or it can also be deployed on a server.

1. Download [jans-cli.pyz](https://github.com/JanssenProject/jans-cli/releases). This package can be built [manually](https://github.com/JanssenProject/jans/tree/main/jans-cli#build-jans-clipyz-manually)

2. Get a client and its associated password. Here, we will use the client id and secret created for config-api. Open a kubectl shell from the top right navigation menu `>_` and run the following commands

    ```TESTCLIENT=$(kubectl get cm cn -o json -n gluu | grep '"jca_client_id":' | sed -e 's#.*:\(\)#\1#' | tr -d '"' | tr -d "," | tr -d '[:space:]')```

    ```TESTCLIENTSECRET=$(kubectl get secret cn -o json -n gluu | grep '"jca_client_pw":' | sed -e 's#.*:\(\)#\1#' | tr -d '"' | tr -d "," | tr -d '[:space:]' | base64 -d)```

3. In the same open kubectl shell, Print and save the values of the test client and test client secret

    ```echo $TESTCLIENT```

    ```echo $TESTCLIENTSECRET```

4. From where you installed it, run the `jans-cli` and try it out

    ```./config-cli.pyz``` 

    Note that the config values are stored in `$Home/.config/jans-cli.ini`. You can edit that file directly to fill in the values, or you can supply them with the command as shown below.

    ```python3 config-cli.pyz --host rancher.gluu.org --client-id TESTCLIENT_VALUE --client_secret TESTCLIENTSECRET_VALUE```

5. Please, follow this [link](https://github.com/JanssenProject/jans/blob/main/docs/user/using-jans-cli) to read the jans-cli docs for a better understanding of the Janssen Command-Line.
   
## External Authentication Service for Rancher.

Using Rancher authentication proxy feature, you can attain centralised user authentication. With this configuration, you can easily authenticate your users and have their requests hit gluu flex.

The proxy integrates with multiple external services like `Keycloak`, `Github`, `OpenLDAP`, `FreeIPA`, `PingIdentity`, `Okta`, `Google OAuth`, `Shibboleth etc`. However in this guide we shall be looking at `Keycloak Identity Provider (Idp)`

SUSE Rancher supports integration with Keycloak using both the OpenID Connect (OIDC) protocol and the SAML protocol. Both implementations are functionally equivalent.

### Configuring Keycloak (SAML)

Prerequisites

1. You must have a [Keycloak IdP Server](https://www.keycloak.org/docs/latest/server_installation/) configured. You could follow this [link](https://www.keycloak.org/docs/11.0/getting_started/) for more summarised steps to install a sample keycloak instance.

2. Create a new SAML client in the keycloak dashboard. Most important settings 

Sign Documents | ON
-- | --




Sign Assertions | ON
-- | --




Client ID | https://rancher.gluu.org/v1-saml/keycloak/saml/metadata
-- | --




Client Name | rancher
-- | --



Client Protocol | SAML
-- | --




Valid Redirect URI | https://rancher.gluu.org/v1-saml/keycloak/saml/acs
-- | --




All other settings ON/OFF | OFF
-- | --

3. Click on the new SAML client and go ahead to create mappers to expose the users field. Navigate to `clients` -> `Mappers` -> `Builtin Protocol Mappers`. Check the boxes and click `Add selected`

4. Next, create a new `Group list` mapper to link a user's groups to the member attribute. Navigate to `clients` -> `Mappers` -> `Create Protocol Mappers`. Set `SAML Attribute NameFormat` -> `Basic`. Set `Single Group Attribute` and `Full group path` to `ON`. Finally click `Save`

5. To get the IDP metadata, head over to `Configure` -> `Realm Settings` -> `General` -> `Endpoints` -> `SAML 2.0 Identity Provider Metadata` and verify the IDP metadata contains the required attributes to identify a user.

### Configuring Keycloak in Rancher

1. Go to the SUSE Rancher UI
2. In the top left corner, click `Users & Authentication`
3. Choose `Auth Provider` in the left navigation menu 
4. Select Keycloak with a blue (SAML) badge.
5. Complete the Configure Keycloak Account form. For help with filling the form, see the [configuration reference](https://rancher.com/docs/rancher/v2.6/en/admin-settings/authentication/keycloak-saml/#configuration-reference).
6. Click Enable after you complete the Configure a Keycloak Account form
7. Rancher redirects you to the IdP login page. Enter credentials that authenticate with Keycloak IdP to validate your Rancher Keycloak configuration.
8. Note that the user you authenticate will be associated as an alternate way to login to the Rancher user you are currently logged in as `admin`. 
All the global permissions, project, and cluster role bindings of this Rancher user will also apply to the Keycloak use






