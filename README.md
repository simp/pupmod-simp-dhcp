[![License](https://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/73/badge)](https://bestpractices.coreinfrastructure.org/projects/73)
[![Puppet Forge](https://img.shields.io/puppetforge/v/simp/dhcp.svg)](https://forge.puppetlabs.com/simp/dhcp)
[![Puppet Forge Downloads](https://img.shields.io/puppetforge/dt/simp/dhcp.svg)](https://forge.puppetlabs.com/simp/dhcp)
[![Build Status](https://travis-ci.org/simp/pupmod-simp-dhcp.svg)](https://travis-ci.org/simp/pupmod-simp-dhcp)

## This is a SIMP module

This module is a component of the [System Integrity Management Platform](https://simp-project.com),
a compliance-management framework built on Puppet.

If you find any issues, they can be submitted to our [JIRA](https://simp-project.atlassian.net/).

Please read our [Contribution Guide](https://simp.readthedocs.io/en/stable/contributors_guide/index.html).

## Module Description

This module sets up a DHCP server. The configuration is primarily pulled from a
SIMP ``rsync`` server.

## Turning `dhcp::dhcpd::syslog` off with simp/rsyslog 11

simp/rsyslog 11 only purges `/etc/rsyslog.simp.d` when
`rsyslog::config::purge_rule_dir` is `true`, which the `simp:defaults` profile
sets. Without the purge, setting `dhcp::dhcpd::syslog` back to `false` leaves
the rule this module wrote (`99_simp_local/XX_dhcpd.conf`) in place, and
rsyslog keeps writing dhcpd messages to the dhcpd log file.

To remove it, declare it absent in Hiera:

```yaml
rsyslog::rules:
  '99_simp_local/XX_dhcpd.conf':
    ensure: absent
```

This only takes effect on nodes where the `rsyslog` class is still in the
catalog, for example through `simp_rsyslog`. Elsewhere, delete the file by
hand. rsyslog reads the change at its next restart, unless
`rsyslog::restart_on_change` or the rsyslog service parameters are set.

## Reference

Plesae see [REFERENCE.md](./REFERENCE.md) for a full reference.

# Development

Please read our [Contribution Guide](https://simp.readthedocs.io/en/stable/contributors_guide/index.html).

Visit the [project homepage](https://simp-project.com) and look at our issues on
[JIRA](https://simp-project.atlassian.net).
