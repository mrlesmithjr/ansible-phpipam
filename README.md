> **This repository is archived and no longer maintained.** Its PHP version detection is broken on every current PHP release. Existing Galaxy installs keep working, but there will be no further fixes.

# ansible-phpipam

Ansible role to install/configure phpIPAM

## Build Status

### GitHub Actions

![Molecule Test](https://github.com/mrlesmithjr/ansible-phpipam/workflows/Molecule%20Test/badge.svg)

### Travis CI

[![Build Status](https://travis-ci.org/mrlesmithjr/ansible-phpipam.svg?branch=master)](https://travis-ci.org/mrlesmithjr/ansible-phpipam)

## Requirements

For any required Ansible roles, review:
[requirements.yml](requirements.yml)

## Usage

Logging into phpIPAM...
http://iporhostname/phpipam/?page=login

Default phpIPAM login is

```bash
admin/ipamadmin
```

## Role Variables

[defaults/main.yml](defaults/main.yml)

## Dependencies

## Example Playbook

[playbook.yml](playbook.yml)

## License

MIT

## Author Information

Larry Smith Jr.

- [@mrlesmithjr](https://twitter.com/mrlesmithjr)
- [mrlesmithjr@gmail.com](mailto:mrlesmithjr@gmail.com)
- [http://everythingshouldbevirtual.com](http://everythingshouldbevirtual.com)

> NOTE: Repo has been created/updated using [https://github.com/mrlesmithjr/cookiecutter-ansible-role](https://github.com/mrlesmithjr/cookiecutter-ansible-role) as a template.
