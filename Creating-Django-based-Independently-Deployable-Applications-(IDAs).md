The configuration repo includes a playbook for generating a new role for Django-based IDAs. This playbook's templates are based on the ecommerce role, and have been used to create a role for the programs service. See either of those roles to get an understanding of exactly what the output will be.

A new IDA role can be created by running the command below. Remember to replace `<role-name>` with your service's name.

```bash
ansible-playbook playbooks/create_django_ida.yml -i "localhost," -c local -e role_name=<role-name>
```

## Completing Role Creation
The template will generate the bulk of the role, but there are still a few items that must be manually set (e.g. port numbers). Search the new role directory for `TODO` statements to find these.

Additionally, a few dependent roles must be updated if your IDA requires specific functionality.

* OAuth 2.0/OpenID Connect (OIDC) support requires updating the `oauth_client_setup` role and playbook to create an OAuth client for your IDA.
* Database support requires updating `edx_local` to create a database and user.
* Devstack/sandbox support requires updating `localdev` to to create a service user.

For a complete example of this configuration, see the [commit that created the programs service configuration](https://github.com/edx/configuration/commit/7c49b8f81d11b71013115c376d1ef7082f3fba48).

# Devstack
Adding the new role to the devstack requires updating a couple items:

1. Add the new role to the **base** `Vagrantfile`.
2. Add the mounted directories for the new service to the `vagrant-devstack.yml` playbook.

Once these changes are made you can test them by creating a new devstack box from the base Vagrantfile. Note that you will need to do this from the directory where the file is located (`configuration/vagrant/base`). After your changes are tested, reviewed, and merged, coordinate with DevOps to release a new base box and move your changes to the **release** Vagrantfile.

An example of the changes made for the programs service can be seen in [edx/configuration#2320](https://github.com/edx/configuration/pull/2320).