|Provider   |Property                |Type   |Description                                                                  |
|-----------|------------------------|-------|-----------------------------------------------------------------|
|base       |account_email <sup>[1]</sup>|string |Pingdom owner email                          |
|base       |user_email <sup>[1]</sup>   |string |Pingdom current user email                   |
|base       |password <sup>[1]</sup>    |string |Pingdom API password                                       |
|base       |appkey <sup>[1]</sup>      |string |Pingdom API key                                               |
|base       |name <sup>[1]</sup>        |string |Contact name, must be unique                                  |
|base       |contact_targets            |array  |Contact targets                                         |

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |log_level                 |string |Set the log level for API requests. (error, warn, info, debug).|
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
Pingdom_contact {
    account_email => Sensitive($pingdom_account_email),
    user_email    => Sensitive($pingdom_user_email),
    password      => Sensitive($pingdom_password),
    appkey        => $pingdom_appkey
}

pingdom_user { 'DevOps Pager':
    ensure          => present,
    contact_targets => [
        { number => '555-123-1213', countrycode => '1', provider='NEXMO', severity='HIGH' },
        { email  => 'devops@company.com', severity='LOW' }
    ]
}
```
