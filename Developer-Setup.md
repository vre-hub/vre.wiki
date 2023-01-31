This page tells you what to do when you're a new team member and need to set up your (CERN) developemnt environment.

# lxplus

# aiadm

# `ssh` config

In order to save some time you can define a `ProxyJump` to go through CERN `lxplus` to your `vm`:

```bash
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