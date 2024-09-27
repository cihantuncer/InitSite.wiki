## Commands

| Command             | Arguments                 | Description                                           |
|---------------------|---------------------------|-------------------------------------------------------|
| deploy              | domain.name               | Deploys site.                                         |
| undeploy            | domain.name               | Undeploys site.                                       |
| alias               | <empty>                   | Shows aliases for all enabled sites.                  |
| alias add           | "alias(es)" domain.name   | Adds provided aliases to <domain.name>.               |
| alias remove        | "alias(es)" domain.name   | Removes provided aliases from <domain.name>.          |
| alias info          | domain.name               | Shows aliases for <domain.name>.                      |
| dns                 | <empty>                   | Shows all internal, lan dns entries.                  |
| dns add             | domain.name               | Adds <domain.name> to internal, lan dns records.      |
| dns remove          | domain.name               | Removes <domain.name> from internal, lan dns records. |
| dns internal        | <empty>                   | Shows all internal dns entries.                       |
| dns internal add    | domain.name               | Adds <domain.name> to internal dns records.           |
| dns internal remove | domain.name               | Removes <domain.name> from internal records.          |
| dns lan             | <empty>                   | Shows all lan dns entries.                            |
| dns lan add         | domain.name               | Adds <domain.name> to lan dns records.                |
| dns lan remove      | domain.name               | Removes <domain.name> from lan records.               |
| cert                | <empty>                   | Shows all generated certificates for enabled sites.   |
| cert renew          | domain.name               | Renews certificate for <domain.name>                  |
| cert create         | domain.name               | Genereates certificate for <domain.name>              |
| cert delete         | domain.name               | Deletes certificate for <domain.name>                 |
| php ver             | domain.name               | Shows current php version for <domain.name>           |
| php ver             | domain.name phpvers       | Changes php version of <domain.name> to provided ver. |
| info                | <empty>                   | Gets information for all enabled sites.               |
| help                | <empty>                   | Shows help.                                           |

## Flags

| Flag               | Arguments                 | Description                                 |
|--------------------|---------------------------|---------------------------------------------|
| -a, --alias        | "alias1.name alias2.name" | Provides alias(es) for related processes.   |
| -pv, --phpversion  | php version e.g., "8.3"   | Provides php version for related processes. |
| --log              | <empty>                   | Writes logs to a file in script path.       |
| -h, --help         | <empty>                   | Get help for selected command.              |

## Settings.conf
### See [settings.conf](https://github.com/cihantuncer/InitSite/wiki/Setting.conf) details on Wiki