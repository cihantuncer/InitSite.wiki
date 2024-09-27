## Site Deployment

###  Deploy website with aliases.
- Vhost file will be created and enabled.
- Php version will be defined to vhost file.
- SSL certificate will be generated and defined to vhost file.
- Dns entries will be added to internal, local dns records for domain and aliases.
- -a, -pv flags are optional.<br>

*Note: Don't provide domains with www prefix. They will be added automatically.*
```
initsite deploy mysite.home -a "mysite.loc my.loc" -pv "7.4"
```

### Undeploy website.
- Vhost file will be removed, site will be disabled.
- SSL certificate will be deleted.
- Dns entries will be removed from internal, local dns records for domain and aliases.
```
initsite undeploy mysite.home
```

## Alias Processes

### Show alias infos for all enabled sites.
```
initsite alias 
```
<br>

### Show alias infos for provided domain.
```
initsite alias info "mysite.home"
```
<br>

### Add aliases to domain.<br>
*Note: Don't provide domains with www prefix. They will be added automatically.*
```
initsite alias add "mysite.internal ms.fun" mysite.home
```
<br>

### Remove aliases from domain.<br>
*Note: Don't provide domains with www prefix. They will be added automatically.*
```
initsite alias add "mysite.internal ms.fun" mysite.home
```
<br>



