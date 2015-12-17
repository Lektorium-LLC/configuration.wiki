The configuration repo includes a playbook for generating a new role for Django-based IDAs. This playbook's templates are based on the ecommerce role, and have been used to create a role for the programs service. See either of those roles to get an understanding of exactly what the output will be.

A new IDA role can be created by running the command below. Remember to replace `<role-name>` with your service's name, and `<port>` with your selected 3-digit port suffix.

```bash
ansible-playbook playbooks/create_django_ida.yml -i "localhost," -c local -e role_name=<role-name> -e port_suffix=<port>
```

# Devstack
Newly built IDAs use docker for their devstack needs. The template will generate a `docker/build/<role-name>` folder that will contain the the `Dockerfile` for your new service. You can build that docker image by running

```bash
docker build -t <role-name>:latest -f docker/build/<role-name>/Dockerfile .
```

You will need at least Docker 1.9.1 for this to work.

Once you've built that dockerfile, you use `docker-compose` from the IDA workspace to actually run your devstack.

# Sandboxes
Adding a new role to sandboxes requires updating the continuous integration playbook (so that all configuration changes are tested), setting up DNS, and updating the script used by Jenkins to provision new sandboxes.

## Continuous Integration
1. Add the new role to the list of roles in `playbooks/edx-east/edx_continuous_integration.yml`.
2. Create a new playbook in `playbooks/edx-east` similar to that of `playbooks/ecommerce.yml`.

## DNS
1. Find the `Add DNS names for services` task in `/playbooks/roles/launch_ec2/tasks/main.yml`.
2. Add your service's name to the list at the end of the task. This will create a DNS entry of the format `<service-name>-<username>.sandbox.edx.org` (e.g. `ecommerce-clintonb.sandbox.edx.org`).

# Ansible Provision
Jenkins uses the script `util/jenkins/ansible-provision.sh` to provision new sandboxes. You'll need to add a few overrides so the sandbox behaves as expected.

1. Add overrides for the nginx ports and version—`<ROLE>_NGINX_PORT`, `<ROLE>_SSL_NGINX_PORT`, `<ROLE>_VERSION`. The ports should be 80 and 443 for SSL. Search for `ECOMMERCE_NGINX_PORT` for an example.
2. In the `$edx_internal` overrides section, add the role's `URL_ROOT` and `SOCIAL_AUTH_REDIRECT_IS_HTTPS` variables in `util/jenkins/ansible-provision.sh`. Search for `ECOMMERCE_ECOMMERCE_URL_ROOT` for an example.

These changes can be tested by provisioning a sandbox as you would normally, but changing the configuration_version to your branch with these changes. *Make sure you test with server_type set to both full_edx_installation and full_edx_installation_from_scratch.* Once your changes are tested, reviewed, and merged, coordinate with DevOps to create a new base AMI.

An example of the changes made for the programs service can be seen in [edx/configuration#2321](https://github.com/edx/configuration/pull/2321).
