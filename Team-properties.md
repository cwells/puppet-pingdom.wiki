### Base properties
|Provider   |Property                  |Type   |Description                                  |
|-----------|--------------------------|-------|-------------------------------------------- |
|base       |account_email <sup>[1]</sup> |string |Pingdom primary email address             |
|base       |user_email <sup>[1]</sup> |string |Pingdom user email address                 |
|base       |password <sup>[1]</sup>   |string |Pingdom password                           |
|base       |appkey <sup>[1]</sup>     |string |Pingdom API key                            |
|base       |name <sup>[1]</sup>       |string |User name, must be unique                  |

<sup>1</sup> Required property.

### Provider-specific properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|team       |users                   |array  |Array of users                               |

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |log_level                 |string |Set the log level for API requests. (error, warn, info, debug). |
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
pingdom_team { 'IT Department':
    ensure => present,
    users  => [
        'Maurice Moss',
        'Roy Trenneman',
        'Jen Barber'
    ]
}
```