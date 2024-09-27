## Site Deployment

###  Deploy website with aliases.
- Vhost file will be created and enabled.
- Php version will be defined to vhost file.
- SSL certificate will be generated and defined to vhost file (Generated domain cert contains aliases and wildcards).
- Domain and aliases DNS entries will be added to internal, local dns records.
- -a, -pv flags are optional.<br>

*Note: Don't provide domains with www prefix. They will be added automatically.*
```
initsite deploy mysite.home -a "mysite.loc my.lan" -pv "7.4"
```

### Undeploy website.
- Vhost file will be removed, site will be disabled.
- SSL certificate will be deleted.
- Dns entries will be removed from internal, local dns records for domain and aliases.
```
initsite undeploy mysite.home
```

## Alias Commands
```
# Show alias infos for all enabled sites.
initsite alias

# Show alias infos for provided domain.
initsite alias info "mysite.home"

# Add aliases to domain.
initsite alias add "mysite.internal ms.fun" mysite.home

# Remove aliases from domain.
initsite alias add "mysite.internal ms.fun" mysite.home
```

## DNS Commands
```
# Show all internal, lan dns entries.
initsite dns

# Show all internal dns entries.
initsite dns internal

# Show all lan dns entries.
initsite dns lan

# Add domain (and www.domain) to internal, lan dns entries.
initsite dns add "mysite.home"

# Add domain (and www.domain) to internal dns entries.
initsite dns internal add "mysite.home"

# Add domain (and www.domain) to lan dns entries.
initsite dns add "mysite.home"

# Remove domain (and www.domain) from internal, lan dns entries.
initsite dns remove "mysite.home"

# Remove domain (and www.domain) from internal dns entries.
initsite dns internal remove "mysite.home"

# Remove domain (and www.domain) from lan dns entries.
initsite dns lan remove "mysite.home"
```

## SSL Certificate Commands
```
# Show all generated ssl certificates for enabled sites.
initsite cert

# Renew/Generate ssl certificate (also changes vhost file certificate parameters) to domain.
initsite cert renew "mysite.home"

# Generate ssl certificate for domain.
initsite cert create "mysite.home"

# Delete domain's ssl certificate.
initsite cert delete "mysite.home"
```

## PHP Commands
```
# Show current PHP version of provided domain.
initsite php ver "mysite.home"

# Renew/Generate ssl certificate (also changes vhost file certificate parameters) to domain.
initsite cert renew "mysite.home"

# Generate ssl certificate for domain.
initsite cert create "mysite.home"

# Delete domain's ssl certificate.
initsite cert delete "mysite.home"
```
