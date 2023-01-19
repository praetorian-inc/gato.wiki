# OpSec Considerations

If you are a Red-Teamer seeking to assess a token's privileges without alerting the organization of your activities, then certain Gato features should be avoided or used with care.

## Enumeration

### Git Clone Logging

Organizations on the GitHub Enterprise plan can query log events for `git clone` operations via the REST API. This means that if you use a compromised PAT to clone hundreds of repositories, and that organization is ingesting these logs into a SIEM, this could trigger an alert.

The `--skip-clones` flag should be used to perform enumeration using API GET requests only, which should not generate any audit log events. The primary method of detecting self-hosted runners will be downloading and parsing workflow run logs (or querying them from the organization/repository if the user is an administrator)

In the future we hope to switch the YAML download feature to use the [Repository Contents API](https://docs.github.com/en/rest/repos/contents?apiVersion=2022-11-28#get-repository-content) which should reduce allow silent enumeration of YAML files.

## Attack

Attacking a repository is an overt action. In a true Red Team, you will be best served using a custom payload that blends within the noise present in the organization you are targeting. Gato offers some options to tweak the IOCs generated as part of the workflow push attack. Examples of this are the branch name and the author of the commit.

It is helpful to review the [GitHub Audit Log Events](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/audit-log-events-for-your-enterprise) documentation to understand which events will be logged.
