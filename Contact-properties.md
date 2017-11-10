|Provider   |Property                |Type   |Description                                                                  |
|-----------|------------------------|-------|-----------------------------------------------------------------|
|base       |username <sup>[1]</sup>    |string |Pingdom username                                                 |
|base       |password <sup>[1]</sup>    |string |Pingdom password                                                 |
|base       |appkey <sup>[1]</sup>      |string |Pingdom API key                                                  |
|base       |name <sup>[1]</sup>        |string |Contact name, must be unique                                     |
|base       |email <sup>[1]</sup>       |string |Contact email address                                            |
|base       |cellphone <sup>[1]</sup>   |string |Contact cellphone number                                         |	
|base       |countrycode <sup>[1]</sup> |string |Phone number country code (e.g. "1" for US)                      |	
|base       |countryiso <sup>[1]</sup>  |string |Country ISO abbreviation, (e.g. "US" for US)                     |	
|base       |defaultsmsprovider      |string |SMS provider (one of 'clickatell', 'bulksms', 'esendex','cellsynt')|                                            
|base       |directtwitter           |boolean|Send tweets as direct messages                                   |	
|base       |paused                  |boolean|Alerts are paused for this contact                               |	
|base       |twitteruser             |string |Twitter username                                                 |	

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |logging                 |string |Set the log level for API requests. (ERROR, INFO, WARN, DEBUG). Setting this to any value incurs a small overhead on every resource check. Leave unset in production for best performance.|
|base       |use_legacy_notifications|boolean|Enable legacy notifications (default: true)|
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
Pingdom_contact {
    username    => Sensitive($pingdom_username),
    password    => Sensitive($pingdom_password),
    appkey      => $pingdom_appkey,
    countrycode => '1',
    countryiso  => 'US'
}

pingdom_contact { 'DevOps':
    ensure    => present,
    email     => 'devops@company.com',
    cellphone => '555-222-4444'
}
```
