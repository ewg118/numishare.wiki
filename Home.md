This wiki provides documentation for deploying and extending Numishare.

# Deployment
The application can be deployed on any platform, but a stable Linux server distribution with a well-maintained package manager is recommended. Since Numishare is deployed on the ANS servers running Ubuntu 16.04 LTS, the following instructions are specific to deploying in Ubuntu, but the steps apply generally to any platform capable of running the Apache Tomcat servlet container. The installation process has been tested with Ubuntu 18.04 LTS, Tomcat 8+ with Java 11, and although the process is nearly identical, several changes have been noted in the pages below.

1. [Installing Tomcat](https://github.com/ewg118/numishare/wiki/Installing-Tomcat)
1. [Deploying Orbeon](https://github.com/ewg118/numishare/wiki/Deploying-Orbeon)
1. [Cloning the Github Numishare Repository](https://github.com/ewg118/numishare/wiki/Cloning-the-Github-Numishare-Repository)
1. [Deploying Solr](https://github.com/ewg118/numishare/wiki/Deploying-Solr)
1. [Deploying eXist-db](https://github.com/ewg118/numishare/wiki/Deploying-eXist)
1. [Tomcat Authentication](https://github.com/ewg118/numishare/wiki/Tomcat-Authentication)
1. [Installing Apache2 and Enabling mod_proxy](https://github.com/ewg118/numishare/wiki/Enabling-Apache-Proxypass)
1. [Numishare Themes](https://github.com/ewg118/numishare/wiki/Numishare-Themes)
1. **Optional:** [Enabling the Feedback form](https://github.com/ewg118/numishare/wiki/Enabling-the-Feedback-form)

# Interfaces
Numishare has two administration interfaces: one for the Numishare superadmin accounts ('numishare-admin' Tomcat role) and one for users that belong to individual projects. If you are running Numishare for the first time, please refer to the Numishare Superadmin documentation, which contains information about creating and configuring new project collections in the eXist XML database.

## Administration
### Numishare Superadmin
* [Collections List](https://github.com/ewg118/numishare/wiki/Collections-List)

### [Project Admin]()
* [Object List (Admin Home)](https://github.com/ewg118/numishare/wiki/Object-List)
* [Edit Object](https://github.com/ewg118/numishare/wiki/Edit-Object)
  - [Linking physical specimens to coin type URIs](https://github.com/ewg118/numishare/wiki/Linking-physical-specimens-to-coin-type-URIs)
* [Modify Settings](https://github.com/ewg118/numishare/wiki/Modify-Settings)