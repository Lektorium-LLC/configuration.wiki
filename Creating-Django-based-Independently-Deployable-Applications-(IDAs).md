The configuration repo includes a playbook for generating a new role for Django-based IDAs. This playbook's templates are based on the ecommerce role, and have been used to create a role for the programs service. See either of those roles to get an understanding of exactly what the output will be.

A new IDA role can be created by running the command below. Remember to replace `<role-name>` with your service's name.

```bash
ansible-playbook playbooks/create_django_ida.yml -i "localhost," -c local -e role_name=<role-name>
```

## Completing Role Creation
The template will generate the bulk of the role, but there are still a few items that must be manually set (e.g. port numbers). Search the new role directory for `TODO` statements to find these.

Additionally, a few dependent roles must be updated if your IDA requires specific functionality.

* OAuth 2.0/OpenID Connect (OIDC) support requires updating the `oauth_client_setup` role and playbook to create an OAuth client for your IDA.
* Database support requires updating `edxlocal` to create a database and user.
* Devstack/sandbox support requires updating `localdev` to to create a service user.

For a complete example of this configuration, see the [commit that created the programs service configuration](https://github.com/edx/configuration/commit/7c49b8f81d11b71013115c376d1ef7082f3fba48).

# Devstack
Adding the new role to the devstack requires updating a couple items:

1. Add the new role to the **base** `Vagrantfile`.
2. Add the mounted directories for the new service to the `vagrant-devstack.yml` playbook.

Once these changes are made you can test them by creating a new devstack box from the base Vagrantfile. Note that you will need to do this from the directory where the file is located (`configuration/vagrant/base`). After your changes are tested, reviewed, and merged, coordinate with DevOps to release a new base box and move your changes to the **release** Vagrantfile.

An example of the changes made for the programs service can be seen in [edx/configuration#2320](https://github.com/edx/configuration/pull/2320).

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
