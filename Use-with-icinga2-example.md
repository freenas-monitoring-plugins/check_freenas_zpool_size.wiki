# Use check_freenas_zpool_size with icinga2 example

Put check_freenas_zpool_size in you PluginDir and make it executable for you icinga user.

Then set commands.conf, services.conf, and hosts.conf properly.

in commands.conf :

    object CheckCommand "freenas-zpool-size" {
            command = [ PluginDir + "/check_freenas_zpool_size" ] 
    
                    arguments = {
                            "-H" = {
                                    value = "$address$"
                                            description = "Host name, IP Address, or unix socket (must be an absolute path)"
                            }
                            "-c" = {
                                    value = "$snmp_crit$"
                                            description = "Critical threshold range(s)"
                            }
                            "-w" = {
                                    value = "$snmp_warn$"
                                            description = "Warning threshold range(s)"
                            }
                            "-z" = {
                                    value = "$zpool_name$"
                                            description = "zpool name to check"
                            }
                            "-u" = {
                                    value = "$zpool_unit$"
                                            description = "zpool unit to display"
                            }
                            "-t" = {
                                    value = "$snmp_timeout$"
                                            description = "Seconds before connection times out (default: 10)"
                            }
                            "-U" = {
                                    value = "$snmpv3_user$"
                                            description = "SNMPv3 username"
                            }
                            "-A" = {
                                    value = "$snmpv3_auth_key$"
                                            description = "SNMPv3 authentication password"
                            }
                            "-X" = {
                                    value = "$snmpv3_priv_key$"
                                            description = "SNMPv3 privacy password"
                            }
                            "-a" = {
                                    value = "$snmpv3_auth_alg$"
                                            description = "SNMPv3 auth proto"
                            }
                            "-x" = {
                                    value = "$snmpv3_priv_alg$"
                                            description = "SNMPv3 priv proto"
                            }
    
                    }
            vars.snmp_warn = "70"
            vars.snmp_crit = "80"
            vars.zpool_unit = "TB"
    }



in services.conf :

    apply Service for (zpool => config in host.vars.zpool_sizes) {

      import "generic-service"

      check_command = "freenas-zpool-size"

      vars += config
    }

in hosts.conf allow the checking for 'freenas-boot' and 'raid' zpool :

    object Host "freenas.example.com" {
      /* Import the default host template defined in `templates.conf`. */
      import "generic-host"
    
      /* Specify the address */
      address = "172.16.0.1"
    
      /* Define notification mail attributes for notification apply rules in `notifications.conf`. */
      vars.notification["mail"] = {
        /* The UserGroup `icingaadmins` is defined in `users.conf`. */
        groups = [ "icingaadmins" ]
      }
    
      vars.zpool_sizes["freenas-boot-size"] = {
        zpool_name = "freenas-boot"
        zpool_unit = "GB"
      }

      vars.zpool_sizes["raid-size"] = {
        zpool_name = "raid"
      }

      vars.snmpv3_user = "myuser"
      vars.snmpv3_auth_key = "myauthkey"
      vars.snmpv3_priv_key = "myprivkey"
      vars.snmpv3_auth_alg = "SHA"
      vars.snmpv3_priv_alg = "AES"
    }
