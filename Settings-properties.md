|Provider   |Property                |Type   |Description                                                                  |
|-----------|---------------------------|-------|-----------------------------------------------------------|
|base       |account_email <sup>[1]</sup>|string |Pingdom owner email                                       |
|base       |user_email <sup>[1]</sup>  |string |Pingdom current user email                                 |
|base       |password <sup>[1]</sup>    |string |Pingdom API password                                       |
|base       |appkey <sup>[1]</sup>      |string |Pingdom API key                                            |
|base       |firstname                  |string |Resource name, must be unique                              |
|base       |lastname                   |string |Resource name, must be unique                              |
|base       |company                    |string |Resource name, must be unique                              |
|base       |email                      |string |Resource name, must be unique                              |
|base       |billing_email              |string |Resource name, must be unique                              |
|base       |cellphone                  |string |Resource name, must be unique                              |
|base       |cellcountrycode            |string |Resource name, must be unique                              |
|base       |cellcountryiso             |string |Resource name, must be unique                              |
|base       |phone                      |string |Resource name, must be unique                              |
|base       |phonecountrycode           |string |Resource name, must be unique                              |
|base       |phonecountryiso            |string |Resource name, must be unique                              |
|base       |address                    |string |Resource name, must be unique                              |
|base       |address2                   |string |Resource name, must be unique                              |
|base       |zip                        |string |Resource name, must be unique                              |
|base       |location                   |string |Resource name, must be unique                              |
|base       |state                      |string |Resource name, must be unique                              |
|base       |description                |string |Resource name, must be unique                              |

<sup>1</sup> Required property.

### Other properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |log_level                 |string |Set the log level for API requests. (error, warn, info, debug).|
|base       |credentials_file        |string |Path to YAML file containing Pingdom credentials. Useful for debugging and testing. Don't use in production. If present, other credential options are ignored.|

### Examples
```puppet
pingdom_settings {
    username  => Sensitive($pingdom_username),
    password  => Sensitive($pingdom_password),
    appkey    => $pingdom_appkey,
    company   => 'Company, Inc.',
    firstname => 'John',
    lastname  => 'Doe',
    email     => 'jdoe@company.com'
}
```
