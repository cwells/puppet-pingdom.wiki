### The importance of `filter_tags`
[0.4.2](https://github.com/cwells/puppet-pingdom/releases/tag/0.4.2) introduced an important new parameter, `filter_tags => []`. This parameter is a list of tags that restrict API queries to only return resources tagged with a tag from this list. The reason this is such an important feature is that it can _vastly_ reduce the amount of traffic being sent from the API as well as the amount of data that must be processed inside the module. Without this feature, _every_ resource will request an HTTP payload containing the _entire_ list of every check in your account. 

Additionally, this feature provides guardrails to help ensure that only the right checks are being manipulated (remember, Pingdom doesn't prevent you from creating checks with duplicate names, even though Puppet ensures uniqueness in the catalog). 

`filter_tags`, when combined with a planned feature (tentatively named `base_tags`), will guarantee that Puppet is only requesting information about the resources you want it to.

You can start by adding this to your manifests:

```puppet
Pingdom_check {
    filter_tags => ['puppet-managed']
}

pingdom_check { 'http://domain.com':
    url  => 'http://domain.com',
    tags => ['puppet-managed']
}
```
Unfortunately, the `filter_tags` parameter doesn't work _quite_ like one would hope. Tags are _or_'d together, rather than _and_'d. This means that `filter_tags => ['foo', 'bar']` will affect resources tagged 'foo' _or_ 'bar', but not require both. As such, the obvious strategy of using an increasing number of tags to pinpoint results won't work (e.g. `filter_tags => ['puppet-managed', 'us-west-2', 'http']` would be an ideal solution, were the API to support it). 

A couple alternate strategies come to mind:

###### delimited tags 
For example, `filter_tags => ['puppet-managed_us-west-2_http]`). Probably won't scale unless you can define domains that are small enough (`us-west-2` might have too many hosts in it).

###### hashed tags
If you have hundreds or thousands of checks to manage, tag each check with the hash of a unique value, and then specify a `filter_tag` on each check with the same hash, e.g. 

```puppet
$tag_hash = sha1($facts['fqdn'])

pingdom_check { "http://${facts['fqdn]}/check":
    type        => 'http',
    url         => "http://${facts['fqdn]}/check",
    tags        => [ $tag_hash, 'puppet-managed' ],
    filter_tags => [ $tag_hash ]
}
```

This would limit the query results to resources tagged with the SHA1 hash of the `$facts['fqdn']` (which would presumably only be a few checks).

---

### Note about properties
If you do not assign a value to a property in your manifest, then that property is considered _unmanaged_ and will not be altered. This means that if you prefer to manage a property such as `contacts` via the web interface, then simply never set the `contacts` property on your check and your manual changes will be left intact.