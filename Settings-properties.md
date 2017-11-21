|Provider   |Property                |Type   |Description                                                                  |
|-----------|---------------------------|-------|-----------------------------------------------------------|
|base       |account_email <sup>[1]</sup>|string |Pingdom owner email                                       |
|base       |user_email <sup>[1]</sup>  |string |Pingdom current user email                                 |
|base       |password <sup>[1]</sup>    |string |Pingdom API password                                       |
|base       |appkey <sup>[1]</sup>      |string |Pingdom API key                                            |
|base       |firstname                  |string |                        |
|base       |lastname                   |string |                            |
|base       |company                    |string |                             |
|base       |email                      |string |                               |
|base       |billing_email              |string |                              |
|base       |cellphone                  |string |                               |
|base       |cellcountrycode            |string |                               |
|base       |cellcountryiso             |string |                              |
|base       |phone                      |string |                              |
|base       |phonecountrycode           |string |                              |
|base       |phonecountryiso            |string |                               |
|base       |address                    |string |                               |
|base       |address2                   |string |                              |
|base       |zip                        |string |                               |
|base       |location                   |string |                              |
|base       |state                      |string |                           |
|base       |description                |string |                          |

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |log_level                 |string |Set the log level for API requests. (error, warn, info, debug).|
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
pingdom_settings { 'Pingdom Settings':
    account_email => Sensitive($pingdom_account_email),
    user_email    => Sensitive($pingdom_user_email),
    password      => Sensitive($pingdom_password),
    appkey        => $pingdom_appkey,
    company       => 'Company, Inc.',
    firstname     => 'John',
    lastname      => 'Doe',
    email         => 'jdoe@company.com'
}
```
