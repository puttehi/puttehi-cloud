# Linode VPS infra

## Usage

First get a token from Linode (PAT with enough access scope), insert in SECRET file:

```sh
# File: ../secrets/SECRET
#!/usr/bin/env bash

export GODADDY_API_KEY=api key
export GODADDY_API_SECRET=api secret
export LINODE_TOKEN=personal access token
```

Then load environment and apply:

```sh
source ../secrets/SECRET
terraform apply
```

## History

puttehi.eu is registered at GoDaddy. Its nameservers were set by hand in the GoDaddy web UI to point to Linode (ns1-5.linode.com), so the DNS zone is managed here. A GoDaddy Terraform provider was tried for this and removed, the GoDaddy keys in SECRET are from that.
