This page tells you what to do when you're a new team member and need to set up your (CERN) development environment.

In these [docs](https://datalake-rucio.docs.cern.ch/) you will be able to find documentation about
 - How to authenticate using the ESCAPE IAM service / OpenID tokens.
   - How to get and upload a x509 certificate to your IAM account.
 - Quickstart with RUCIO CLI basic commands.
   - How to explore the ESCAPE Data Lake, upload files and create scopes.
 - Documentation about the Reana - Rucio integration.
 - Basic documentation on the GitOps monitoring infra.

# CERN Services

## lxplus

## aiadm

## `ssh` config

In order to save some time you can define a `ProxyJump` to go through CERN `lxplus` to your `vm`:

```bash
# ** Working for MAC OS. Might differ for Linux/Windows OS **

# Use ssh agent if you want to forward your rsa key securely!
ForwardAgent yes

# Enable ssh <pcname>, which resolves to <pcname>.cern.ch
CanonicalDomains cern.ch
CanonicalizeHostname yes

Host lxplus
  HostName lxplus

Host lxplus8
  HostName lxplus8

Host local
  HostName local

Host *.cern.ch
  User <user>
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  ForwardX11 yes

Host vm
    HostName <your-vm>.cern.ch
    User root
    ProxyJump lxplus
    AddressFamily inet
```

## Kerberos
 - To set up Kerberos in your computer, follow this documentation: [Accessing CERN Linux machines via Kerberos](https://linux.web.cern.ch/docs/kerberos-access/#accessing-cern-linux-machines-via-kerberos).
     - For MAC users:
         - Installation for [MAC clients](https://devices.docs.cern.ch/devices/mac/AboutKerberosAndSsh/).
         - If you have installed `conda` before setting up Kerberos have a look to [troubleshooting](https://devices.docs.cern.ch/devices/mac/AboutKerberosAndSsh/#troubleshooting).

## 2FA 
 - Follow this [documentation](https://auth.docs.cern.ch/user-documentation/two-factor-authentication/).
 - Within this link you will find a step-by-step tutorial (CERN login needed).

## Create a VM in OpenStack@CERN
 - Follow the [CERN OpenStack documentation](https://clouddocs.web.cern.ch/tutorial/create_your_openstack_profile.html)

# Tools

## DBeaver

### Connect to the GitOps DB

 - Download the DBeaver
 - Credentials can be found in the CERN VRE `tbag` in `aiadm`
 - Open `DBeaver` > tab `Database` > `New database connection` > `Oracle`
   - Complete the following fields with the information found in `tbag`: `Host`, `Port`, `Database (service Name)`, `Username` and `Password`.
