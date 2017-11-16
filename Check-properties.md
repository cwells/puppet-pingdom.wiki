### Base properties
|Provider   |Property                    |Type   |Description                                  |
|-----------|----------------------------|-------|-------------------------------------------- |
|base       |account_email <sup>[1]</sup>|string |Pingdom owner email                          |
|base       |user_email <sup>[1]</sup>   |string |Pingdom current user email                   |
|base       |password <sup>[1]</sup>     |string |Pingdom password                             |
|base       |appkey <sup>[1]</sup>       |string |Pingdom API key                              |
|base       |name <sup>[1]</sup>         |string |Check name, must be unique                   |
|base       |host <sup>[1]</sup>         |string |Target host                                  |
|base       |contacts                    |array  |List of contact names for this check (list of strings). These contacts resources will be autorequired, so it's not necessary to `require` them explicitly in the check.| 
|base       |ipv6                        |boolean|Use ipv6 instead of ipv4 unless `host` is ipv4 address                      |	
|base       |notifyagainevery        |integer|Notify again every n result. 0 means that no extra notifications will be sent|
|base       |notifywhenbackup        |boolean|Notify when back up again                    |
|base       |paused                  |boolean|Paused                                       |
|base       |probe_filters           |array  |Filters used for probe selections (NA, EU, APAC)                            | 
|base       |resolution              |integer|Check resolution (1, 5, 15, 30, 60)          |
|base       |sendnotificationwhendown|boolean|Send notification when down n times          |
|base       |tags                    |array  |Check tags. Can only include alphanumeric, hyphen, and underscore characters (list of strings)                 |
|base       |use_legacy_notifications|boolean|Whether to use legacy (simple) notifications |

<sup>1</sup> Required property.

### Provider-specific properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|dns        |expectedip <sup>[1]</sup> |string |IP address to expect                         |
|dns        |nameserver <sup>[1]</sup> |string |DNS server to use                            |
|http       |url <sup>[1]</sup>        |string |URL to check                                 |
|http       |auth                    |string |String of the form "username:password"       |
|http       |encryption              |boolean|Use encryption                               |
|http       |port                    |integer|Port to check                                |
|http       |postdata                |hash   |Hash of POST parameters                      |
|http       |requestheaders          |hash   |Hash of HTTP request headers                 |
|http       |shouldcontain           |string |HTTP response should contain this string     |
|http       |shouldnotcontain        |string |HTTP response should not contain this string |
|httpcustom |url <sup>[1]</sup>        |string |URL to check                                 |
|httpcustom |additionalurls          |array  |Array of strings with URLs (including scheme)|
|httpcustom |auth                    |string |String of the form "username:password"       |
|httpcustom |encryption              |boolean|Use encryption                               |
|httpcustom |port                    |integer|Port to check                                |
|imap       |encryption              |boolean|Use encryption                               |
|imap       |port                    |integer|Port to check                                |
|imap       |stringtoexpect          |string |Response should contain this string          |
|ping       |                        |       |                                             |
|pop3       |encryption              |boolean|Use encryption                               | 
|pop3       |port                    |integer|Port to check                                | 
|pop3       |stringtoexpect          |string |Response should contain this string          | 
|smtp       |auth                    |string |String of the form "username:password"       |
|smtp       |encryption              |boolean|Use encryption                               |      
|smtp       |port                    |integer|Port to check                                | 
|smtp       |stringtoexpect          |string |Response should contain this string          |
|tcp        |port                    |integer|Port to check                                | 
|tcp        |stringtosend            |string |String to send                               |
|tcp        |stringtoexpect          |string |Response should contain this string          |
|udp        |port                    |integer|Port to check                                | 
|udp        |stringtosend            |string |String to send                               |
|udp        |stringtoexpect          |string |Response should contain this string          |

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |autotags                |boolean|Whether to automatically populate `tags` and `filter_tags` with a hashed tag. Eliminates the need to manually specify `filter_tags`. [Further reading](https://github.com/cwells/puppet-pingdom/wiki/All-about-tagging:-autofilter,-filter_tags).|
|base       |filter_tags             |array  |List of tags to restrict actions to. It is **strongly** suggested to use this option (or the `autotags` option) as it can significantly reduce the communications overhead with the API as well as the amount of data to be processed. `filter_tags => ['foo', 'bar']` would restrict actions to checks tagged with `'foo'` or `'bar'`. [Further reading](https://github.com/cwells/puppet-pingdom/wiki/All-about-tagging:-autofilter,-filter_tags).|
|base       |logging                 |string |Set the log level for API requests. (ERROR, INFO, WARN, DEBUG). Setting this to any value incurs a small overhead on every resource check. Leave unset in production for best performance.|
|base       |use_legacy_notifications|boolean|Enable legacy notifications (default: true)|
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
Pingdom_check {
    username    => Sensitive($pingdom_username),
    password    => Sensitive($pingdom_password),
    appkey      => $pingdom_appkey,
    contacts    => [
        'DevOps',
        'DevOps Pager'
    ],
    paused      => true,
    filter_tags => ['puppet-managed']
}

pingdom_check { "http://${facts['fqdn']}/check":
    ensure           => present,
    provider         => 'http',
    host             => $facts['fqdn'],
    url              => '/check',
    postdata         => Sensitive({
        username => 'admin',
        password => 'p@ssw0rd'
    }),
    requestheaders   => {
        'Content-Type' => 'x-application/json',
        'Auth-Token'   => Sensitive('XXX892N123456')
    },
    shouldcontain    => 'healthy',
    resolution       => 5,
    ipv6             => false,
    notifyagainevery => 0,
    notifywhenbackup => false,
    tags             => ['http', 'puppet-managed']
}
```