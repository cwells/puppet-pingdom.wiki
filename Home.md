### Providers and properties
#### http
- host 
- port
- url
- auth
- encryption

#### httpcustom
- host 
- port
- url
- auth
- encryption
- additionalurls

#### dns
- host
- expectedip
- nameserver

#### imap
- host
- port
- stringtoexpect
- encryption

#### ping 
- host

#### pop3
- host
- port
- stringtoexpect
- encryption

#### smtp
- host
- port
- auth
- stringtoexpect
- encryption

#### tcp
- host
- port
- stringtosend
- stringtoexpect

#### common properties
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