### Provider-specific properties

|Provider   |Property                |Type   |Description                                  |Functional|
|-----------|------------------------|-------|-------------------------------------------- |----------|
|dns        |expectedip              |string |IP address to expect                         |          |
|dns        |nameserver              |string |DNS server to use                            |          |
|http       |port                    |integer|Port to check                                |          |
|http       |url                     |string |URL to check                                 |          |
|http       |auth                    |string |"username:password"                          |          |
|http       |encryption              |boolean|Use encryption                               |          |
|http       |shouldcontain           |string |HTTP response should contain this string     |          |
|http       |shouldnotcontain        |string |HTTP response should not contain this string |          |
|http       |postdata                |hash   |Hash of POST parameters                      |          |
|http       |requestheaders          |hash   |Hash of HTTP request headers                 |          |
|httpcustom |port                    |integer|Port to check                                |          |
|httpcustom |url                     |string |URL to check                                 |          |
|httpcustom |auth                    |string |"username:password"                          |          |
|httpcustom |encryption              |boolean|Use encryption                               |          |
|httpcustom |shouldcontain           |string |HTTP response should contain this string     |          |
|httpcustom |shouldnotcontain        |string |HTTP response should not contain this string |          |
|httpcustom |postdata                |hash   |Hash of POST parameters                      |          |
|httpcustom |requestheaders          |hash   |Hash of HTTP request headers                 |          |
|httpcustom |additionalurls          |array  |Array of strings with URLs (including scheme)|          |
|imap       |port                    |integer|Port to check                                |          |
|imap       |stringtoexpect          |string |Response should contain this string          |          |
|imap       |encryption              |boolean|Use encryption                               |          |
|ping       |                        |       |                                             |          |
|pop3       |port                    |integer|Port to check                                |          | 
|pop3       |stringtoexpect          |string |Response should contain this string          |          | 
|pop3       |encryption              |boolean|Use encryption                               |          | 
|smtp       |port                    |integer|Port to check                                |          | 
|smtp       |auth                    |string |"username:password"                          |          |     
|smtp       |stringtoexpect          |string |Response should contain this string          |          |
|smtp       |encryption              |boolean|Use encryption                               |          | 
|tcp        |port                    |integer|Port to check                                |          | 
|tcp        |stringtosend            |string |String to send                               |          |
|tcp        |stringtoexpect          |string |Response should contain this string          |          |
|udp        |port                    |integer|Port to check                                |          | 
|udp        |stringtosend            |string |String to send                               |          |
|udp        |stringtoexpect          |string |Response should contain this string          |          |
|           |name                    |string |Check name, must be unique                   |          |
|           |host                    |string |Target host                                  |          |	
|           |paused                  |boolean|Paused                                       |          |
|           |resolution              |integer|Check resolution (1, 5, 15, 30, 60)
|           |sendnotificationwhendown|boolean|Send notification when down n times
|           |notifyagainevery        |integer|Notify again every n result. 0 means that no extra notifications will be sent
|           |notifywhenbackup        |boolean|Notify when back up again
|           |tags                    |array  |Check tags (list of strings)
|           |probe_filters           |array  |Filters used for probe selections (list of strings)
|           |ipv6                    |boolean|Use ipv6 instead of ipv4 unless `host` is ipv4 address
|           |responsetime_threshold  |integer|Triggers a down alert if the response time exceeds threshold specified in ms
|           |contacts                |array  |List of email addresses listed as contacts for this check (list of strings)
|           |use_legacy_notifications|boolean|Whether to use legacy (simple) notifications.

### Resources
[Pingdom API Reference](https://www.pingdom.com/resources/api/2.0)
### Resources
[Pingdom API Reference](https://www.pingdom.com/resources/api/2.0)