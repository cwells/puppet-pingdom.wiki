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

#### Example
```puppet
Pingdom_contact {
    username    => $pingdom_username,
    password    => $pingdom_password,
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
