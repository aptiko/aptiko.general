.. _docker:

======
docker
======

Overview
========

This is an Ansible role for installing Docker on Debian/Ubuntu. It merely
installs it. To configure it, use the ``community.docker`` collection.

If :data:`base_setup_firewall` is ``true``, the role also allows containers
on Docker's default network (``docker0``) to open outgoing connections, for
example to an SMTP or LDAP server. New connections from other machines to
containers are still dropped, even to published ports; use a reverse proxy
on the host. For containers on other Docker networks, add a rule to
:file:`/etc/nftables/ansible-forward.nft`, as described in the :ref:`base`
role. The base role must run before this one.

Example
=======

::

  tasks:
    - aptiko.general.docker
