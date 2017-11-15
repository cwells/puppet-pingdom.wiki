### Base properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |username <sup>[1]</sup>   |string |Pingdom username                           |
|base       |password <sup>[1]</sup>   |string |Pingdom password                           |
|base       |appkey <sup>[1]</sup>     |string |Pingdom API key                            |
|base       |name <sup>[1]</sup>       |string |User name, must be unique                  |

<sup>1</sup> Required property.

### Provider-specific properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|user       |contact_targets         |array  |Array of contact targets (email or sms). Email takes has one required parameter, `email`. SMS takes two required parameters, `number` and `countrycode`. You may specify a `severity` level for both.|
|user       |primary                 |boolean|Flags this contact as the "Owner" in the UI. Doesn't confer additional privileges. Only one user can be flagged as `primary`, although Puppet can't enforce that.|

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |logging                 |string |Set the log level for API requests. (ERROR, INFO, WARN, DEBUG). Setting this to any value incurs a small overhead on every resource check. Leave unset in production for best performance.|
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
pingdom_user { 'DevOps':
    ensure          => present,
    contact_targets => [
        { email  => 'devops@domain.com' },
        { number => '555-123-1212', countrycode => '1' }
    ]
}
```