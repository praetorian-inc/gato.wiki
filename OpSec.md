# OpSec Considerations

If you are a Red-Teamer seeking to assess a token's privileges without alerting the organization of your activities, then certain Gato features should be avoided or used with care.

## Enumeration

### Git Clone Logging

Organizations on the GitHub Enterprise plan can query log events for `git clone` operations via the REST API. This means that if you use a compromised PAT to clone hundreds of repositories, and that organization is ingesting these logs into a SIEM, this could trigger an alert.

The `--skip-clones` flag should be used to perform enumeration using API GET requests only, which should not generate any audit log events. The primary method of detecting self-hosted runners will be downloading and parsing workflow run logs (or querying them from the organization/repository if the user is an administrator)

## Attack

Attacking a repository is an overt action. In a true Red-Team, you will be best served using a custom payload that blends within the noise present in the organization you are targeting. Gato does offer some options to tweak the IOCs that will be generated as part of the workflow push attack.

