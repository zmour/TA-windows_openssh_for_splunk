Windows OpenSSH Add-on for Splunk

**Download:** [TA-windows_openssh_for_splunk-1.2.0.tgz](https://github.com/zmour/TA-windows_openssh_for_splunk/releases/latest)
=================================
Version 1.2.0 - Author: Ali Zemour (ali.zemour@gmail.com) - License: Apache 2.0

Collects and parses the logs of the OpenSSH server shipped with Windows (Windows Server 2019+,
Windows 10/11 "OpenSSH Server" optional feature) and maps them to the CIM Authentication data model.

Compatibility: Splunk Enterprise and Splunk Cloud 9.0+. No Python, no network access, no credential.

Where to install
  * Windows servers running sshd (universal forwarder): enable one input in inputs.conf (local/)
      [WinEventLog://OpenSSH/Operational]          default sshd logging (event log)
      [monitor://C:\ProgramData\ssh\logs\sshd.log]   when sshd_config has "SyslogFacility LOCAL0"
  * Indexers / heavy forwarders (Splunk Cloud: indexers): the OpenSSH/Operational channel is given the
    sourcetype windows:openssh at index time, so the Windows add-on knowledge objects do not apply.
  * Search heads: extractions, CIM mapping, eventtypes and tags.

Tip: "LogLevel VERBOSE" in C:\ProgramData\ssh\sshd_config adds the public key fingerprint of each
publickey login (key_type, key_fingerprint fields).

Fields
  user, src, src_port, dest, app=sshd, action (success / failure), authentication_method
  (publickey, password, keyboard-interactive, gssapi), reason (bad credentials, invalid user, too many
  authentication attempts, AllowUsers/DenyUsers refusal), signature, key_type, key_fingerprint, message.
Eventtypes / tags
  windows_openssh_authentication -> authentication (CIM Authentication)
  windows_openssh_session_end    -> network, session, end

Example searches
  | tstats count from datamodel=Authentication where Authentication.app=sshd by Authentication.action Authentication.src Authentication.dest
  eventtype=windows_openssh_authentication action=failure | stats count dc(user) as users by src | where count > 20
  sourcetype=windows:openssh authentication_method=publickey action=success | stats values(key_fingerprint) by user

Release notes
-------------
1.2.0
- New icon and logo.

## License

Apache-2.0. Bundled libraries keep their own license.
