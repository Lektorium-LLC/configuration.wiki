The configuration repo includes a playbook for generating a new role for Django-based IDAs. This playbook's templates are based on the ecommerce role, and have been used to create a role for the programs service. See either of those roles to get an understanding of exactly what the output will be.

A new IDA role can be created by running the command below. Remember to replace `<role-name>` with your service's name.

```bash
ansible-playbook playbooks/create_django_ida.yml -i "localhost," -c local -e role_name=<role-name>
```

The template will generate the bulk of the role, but there are still a few items that must be manually set (e.g. port numbers). Search the new role directory for `TODO` statements to find these.

# Devstack
Adding the new role to the devstack requires updating a few items:

* Vagrantfile
* vagrant-devstack playbook
* 