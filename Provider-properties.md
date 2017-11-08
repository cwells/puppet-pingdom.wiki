|Provider   |Property   |Type   |Description          |Notes|
|-----------|-----------|-------|---------------------|-----|
|dns        |expectedip |string | IP address to expect|     |
|dns        |nameserver |string |DNS server to use    |     |
|http       |port       |integer|Port to check        |     |
|http       |url        |string |URL to check         |     |
|http       |auth       |string |"username:password"  |     

|
#### dns
- expectedip [String]
- nameserver [String]

#### http
- port [Integer]
- url [String]
- auth
- encryption
- shouldcontain,
- shouldnotcontain
- postdata
- requestheaders

#### httpcustom
- port
- url
- auth
- encryption
- shouldcontain,
- shouldnotcontain
- postdata
- requestheaders
- additionalurls

#### imap
- port
- stringtoexpect
- encryption

#### ping 

#### pop3
- port
- stringtoexpect
- encryption

#### smtp
- port
- auth
- stringtoexpect
- encryption

#### tcp
- port
- stringtosend
- stringtoexpect

#### udp
- port
- stringtosend
- stringtoexpect

### Common properties
- **name** Check name, must be unique per Puppet constraints [String]	
- **host** Target host [String]	
- **paused** Paused	[Boolean]
- **resolution** Check resolution [Integer (1, 5, 15, 30, 60)]
- **sendnotificationwhendown** Send notification when down n times	[Integer]
- **notifyagainevery** Notify again every n result. 0 means that no extra notifications will be sent. [Integer]
- **notifywhenbackup** Notify when back up again [Boolean]
- **tags** Check tags. [List of Strings]	
- **probe_filters**	Filters used for probe selections. [Array]	
- **ipv6** Use ipv6 instead of ipv4, if an IP address is provided as `host` property, this will be overridden by the IP address version. [Boolean]
- **responsetime_threshold** Triggers a down alert if the response time exceeds threshold specified in ms [Integer]	
- **contacts** List of email addresses listed as contacts for this check [Array of strings]
- **use_legacy_notifications** Whether to use legacy (simple) notifications. [Boolean defaults to true]

### Resources
[Pingdom API Reference](https://www.pingdom.com/resources/api/2.0)