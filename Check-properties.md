
### Base properties

|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|base       |name<sup>1</sup>        |string |Check name, must be unique                   |
|base       |host<sup>1</sup>        |string |Target host                                  |	
|base       |paused                  |boolean|Paused                                       |
|base       |resolution              |integer|Check resolution (1, 5, 15, 30, 60)
|base       |sendnotificationwhendown|boolean|Send notification when down n times
|base       |notifyagainevery        |integer|Notify again every n result. 0 means that no extra notifications will be sent
|base       |notifywhenbackup        |boolean|Notify when back up again
|base       |tags                    |array  |Check tags (list of strings)
|base       |probe_filters           |array  |Filters used for probe selections (list of strings)
|base       |ipv6                    |boolean|Use ipv6 instead of ipv4 unless `host` is ipv4 address
|base       |responsetime_threshold  |integer|Triggers a down alert if the response time exceeds threshold specified in ms
|base       |contacts                |array  |List of contact names for this check (list of strings). These contacts resources will be autorequired, so it's not necessary to `require` them explicitly in the check. 
|base       |use_legacy_notifications|boolean|Whether to use legacy (simple) notifications.

<sup>1</sup> Required property.

### Provider-specific properties
|Provider   |Property                |Type   |Description                                  |
|-----------|------------------------|-------|-------------------------------------------- |
|dns        |expectedip<sup>1</sup>  |string |IP address to expect                         |
|dns        |nameserver<sup>1</sup>  |string |DNS server to use                            |
|http       |port                    |integer|Port to check                                |
|http       |url<sup>1</sup>         |string |URL to check                                 |
|http       |auth                    |string |String of the form "username:password"       |
|http       |encryption              |boolean|Use encryption                               |
|http       |shouldcontain           |string |HTTP response should contain this string     |
|http       |shouldnotcontain        |string |HTTP response should not contain this string |
|http       |postdata                |hash   |Hash of POST parameters                      |
|http       |requestheaders          |hash   |Hash of HTTP request headers                 |
|httpcustom |port                    |integer|Port to check                                |
|httpcustom |url<sup>1</sup>         |string |URL to check                                 |
|httpcustom |auth                    |string |String of the form "username:password"       |
|httpcustom |encryption              |boolean|Use encryption                               |
|httpcustom |shouldcontain           |string |HTTP response should contain this string     |
|httpcustom |shouldnotcontain        |string |HTTP response should not contain this string |
|httpcustom |postdata                |hash   |Hash of POST parameters                      |
|httpcustom |requestheaders          |hash   |Hash of HTTP request headers                 |
|httpcustom |additionalurls          |array  |Array of strings with URLs (including scheme)|
|imap       |port                    |integer|Port to check                                |
|imap       |stringtoexpect<sup>1</sup>|string |Response should contain this string          |
|imap       |encryption              |boolean|Use encryption                               |
|ping       |                        |       |                                             |
|pop3       |port                    |integer|Port to check                                | 
|pop3       |stringtoexpect          |string |Response should contain this string          | 
|pop3       |encryption              |boolean|Use encryption                               | 
|smtp       |port                      |integer|Port to check                                | 
|smtp       |auth                      |string |String of the form "username:password"       |     
|smtp       |stringtoexpect            |string |Response should contain this string          |
|smtp       |encryption                |boolean|Use encryption                               | 
|tcp        |port<sup>1</sup>          |integer|Port to check                                | 
|tcp        |stringtosend<sup>1</sup>  |string |String to send                               |
|tcp        |stringtoexpect<sup>1</sup>|string |Response should contain this string          |
|udp        |port<sup>1</sup>          |integer|Port to check                                | 
|udp        |stringtosend<sup>1</sup>  |string |String to send                               |
|udp        |stringtoexpect<sup>1</sup>|string |Response should contain this string          |

<sup>1</sup> Required property.