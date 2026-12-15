.. _base:

====
base
====

Overview
========

This is an Ansible role for applying common configuration to all Debian
machines. It installs common packages, installs the root ssh keys and
authorized keys, and configures sshd's root login.  It can also manage
locales, sudo, ntpsec, unattended-upgrades, nftables and fail2ban.

Parameters
==========

.. data:: base_ssh_pub_key
          base_ssh_priv_key

   Optional. Root's RSA ssh keys.

.. data:: base_root_authorized_keys

   Optional. A list of strings. Any other keys are removed from root's
   authorized_keys. If unspecified, the root's authorized keys are not
   touched.

.. data:: base_agent_authorized_keys

   Optional. A list of ssh public keys for ``agent``, an account meant for
   an AI agent or other helper that logs in to diagnose problems. If
   nonempty, the role creates ``agent`` as a member of the ``adm`` and
   ``systemd-journal`` groups, so it can read :file:`/var/log` and the
   journal, but without sudo or other root access. Any other keys are
   removed from its authorized_keys. Each key is prefixed with the
   ``restrict,pty`` options, which allow an interactive shell but forbid
   port, agent and X11 forwarding; a key may start with further options,
   such as ``from="192.0.2.1" ssh-ed25519 AAAA...``. If empty (the
   default), the account is removed, together with its home directory,
   but only if its comment (GECOS) field is ``aptiko.general diagnostic
   agent``, which the role sets when it creates it; an unrelated
   ``agent`` user is left alone.

   Logs and world-readable files may contain secrets, which the agent will
   be able to read.

.. data:: base_configure_sshd

   Optional. Whether to configure the SSH server. Defaults to ``true``.
   Set to ``false`` on machines without sshd. This leaves root SSH keys
   and firewall configuration under their existing settings.

.. data:: base_ssh_port

   Optional. The port on which the ssh server will be listening. The
   default is 22. If this is changed, you will then need to reconfigure
   Ansible so that, in next runs, it connects to the new port.

.. data:: base_ssh_permit_root_login

   Optional. Sets the ssh ``PermitRootLogin`` option. Accepted values are
   ``yes``, ``prohibit-password``, ``forced-commands-only``, ``no``, and
   ``ignore``. The default, ``ignore``, leaves the option untouched.

.. data:: base_ssh_allowed_ip_addresses

   Optional. A list of IP addresses or networks from which access to ssh
   will be allowed. The list can includes both IPv4 and IPv6 addresses
   and networks. The default is to allow access to all addresses. This
   affects the configuration of the firewall.

.. data:: base_setup_firewall

   Optional. Whether to configure nftables and fail2ban. The default is
   ``false``.

.. data:: base_disable_tmpfs_for_tmp

   Optional. Whether to prevent :file:`/tmp` from using tmpfs by masking
   ``tmp.mount``. The default is ``false``.

.. data:: base_unattended_upgrades

   Optional. Set to ``present`` to install unattended-upgrades, ``absent``
   to uninstall it, or ``ignore`` to leave it untouched. The default is
   ``ignore``.

.. data:: base_sudo
          base_ntpsec

   Optional. Set each parameter to ``present`` to install the corresponding
   package, ``absent`` to uninstall it, or ``ignore`` to leave it untouched.
   The default is ``ignore``.

.. data:: base_locales

   Optional. A list of locales to generate. If nonempty, the role installs
   the locales package and generates the listed locales. If empty, the
   package and locales are left untouched. The default is an empty list.

.. data:: base_use_fail2ban

   Optional. Whether to install fail2ban and enable its ssh jail. The
   default is ``true``. This has no effect unless
   :data:`base_setup_firewall` is ``true``.

.. data:: prometheus_server_ips

   See the :ref:`prometheus` role.

.. data:: base_journald_forward_to_syslog

   By default, Debian systems forward journal entries to syslog, so they
   are duplicated in :file:`/var/log/syslog`. Set this to the string ``"yes"``
   to enable forwarding, ``"no"`` to disable it, or ``ignore`` to leave the
   option untouched. The default is ``ignore``.

Updates
=======

The role contains an update task set that performs ``apt update``, ``apt
upgrade``, ``apt autoremove``, and checks whether a restart is required.
Run it like this (this will restart the machine if needed)::

    ansible-playbook playbook.yml --tags update,restart

If you don't specify the ``restart`` tag, the machines will not be
automatically restarted; only a warning will be shown if a restart is
needed.

Firewall
========

When :data:`base_setup_firewall` is ``true``, the role installs nftables
and removes ferm. If, in another role or play, you need to add a firewall
rule, add a line to
:file:`/etc/nftables/ansible-late.nft`, like this::

    - name: Allow http and https through firewall
      lineinfile:
        path: /etc/nftables/ansible-late.nft
        line: "tcp dport { http, https } accept"
      notify: Reload nftables

The file :file:`/etc/nftables/ansible-late.nft` is appropriate for such
additional ACCEPT rules. If you want a rule to be applied early, use
:file:`/etc/nftables/ansible-early.nft` instead. This is useful for DROP
rules. Example::

    - name: Cut misbehaving machine at the firewall
      lineinfile:
        path: /etc/nftables/ansible-early.nft
        line: "ip saddr 18.19.20.21 drop"
      notify: Reload nftables

These two files only affect traffic to the server itself. Forwarded traffic,
such as that of Docker containers, is dropped unless a rule in
:file:`/etc/nftables/ansible-forward.nft` accepts it. The :ref:`docker` role
adds such a rule for Docker's default network.

OBVIOUS WARNING: Make an error and you're locked out!
