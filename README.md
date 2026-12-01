# WATS DB Converter Host

Reads test results from production databases and sends them to WATS as test and repair reports. What the host reads
is decided by plugins: each plugin knows one kind of database.

## Integration Details

| Property | Value |
|----------|-------|
| **Category** | WATS DB Converter Host |
| **Type** | Windows desktop app + Windows service |
| **Installer** | `WATS-DBConverterHost-Setup-<version>.msi` |
| **Platform** | Windows 10/11 or Windows Server, x64 (.NET runtime included) |
| **Plugins** | Installed separately, as plugin packages (`.zip`) |
| **Sends to WATS** | Directly to the WATS server (WRML), or through a WATS Client on the same PC (TDM) |

## About

The host runs as a Windows service that polls the configured databases and sends what it finds to WATS. The desktop
app is where you install plugins, add database connections and set up jobs. A job polls one connection: it remembers
how far it has read, so it continues where it stopped after a restart, and keeps a history of what it has sent.

The host itself knows no database format. Plugins are released separately, so a plugin can be updated without a new
host, and the host can run several plugins side by side.

## Getting Started

* [What is WATS?](https://wats.com)
* [WATS Documentation](https://support.wats.com)

## Download

Download the installer from the [Releases](https://github.com/theWATScompany/wats-dbconverter-host/releases/latest)
page. Plugins are released separately, each with its own installation instructions.

## Requirements

- Windows 10/11 or Windows Server, x64. No .NET installation is needed: the runtime is included.
- Network access to the database the plugin reads, and to your WATS server.
- A WATS API token from the WATS portal, to send reports directly to WATS (WRML). To send through a WATS Client
  (TDM) instead, the WATS Client must be installed on the same PC.
- Administrator rights to install, and to change the WATS server settings.

## Installation

1. Run `WATS-DBConverterHost-Setup-<version>.msi`.
2. Open **WATS DB Converter Host** from the Start menu.
3. **Host settings:** enter your WATS server URL and API token (Windows asks for administrator approval).
4. **Plugins:** install the plugin package (`.zip`) for your database.
5. **Database:** add a connection to the database. A connection can use a SQL login, a Windows account, or your own
   Windows login.
6. **Jobs:** add a job for the connection and start it. The plugin's README describes its settings.

## Upgrading from an earlier version

Run the new installer over the old one. It replaces earlier versions of the WATS DB Converter Host, including the
older vendor-specific host installers (for example "WATS DB Converter Host – Koh Young KSMART"). Your connections,
jobs and job positions are kept.

**Check that the old version is gone:** in Windows *Settings → Apps → Installed apps*, only **WATS DB Converter Host**
with the new version should be listed. If an older entry is still there, uninstall it, then run this installer again
and choose *Repair*.

## Troubleshooting

### The window is blank (white) after installing a plugin

The plugin needs a newer host than the one installed. Install the latest host from
[Releases](https://github.com/theWATScompany/wats-dbconverter-host/releases/latest), then open the host again. Each
plugin release says which host version it needs.

### Reports don't reach WATS

- Check the WATS server URL and API token in **Host settings**, and that *Work offline* is off.
- Reports wait in the host's queue while the server can't be reached and are sent when it is back.
- In TDM mode, reports go to the WATS Client's queue: check that the WATS Client is running and connected.
- The **Logs** view shows why a report was not sent.

### Other issues

Contact support@wats.com and attach the host's log files (**Logs** → *Open folder*).

## Resources

- [GitHub Repository](https://github.com/theWATScompany/wats-dbconverter-host)
- [WATS Documentation](https://support.wats.com)

## License

See [LICENSE](LICENSE.md) for details.
