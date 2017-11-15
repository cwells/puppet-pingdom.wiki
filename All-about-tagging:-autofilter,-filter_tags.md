### Autofilter
[0.5.0](https://github.com/cwells/puppet-pingdom/releases/tag/0.4.2) introduced the concept of autofilters. This feature is enabled like so:

```puppet
Pingdom_check {
    autofilter => true
}
```
Enabling this feature causes all checks created by Puppet to automatically have a tag injected that is composed of a shortened SHA1 hash of the check `name` prefixed with "puppet-", e.g. `puppet-0e5f0eb`. The purpose of this tag is to allow the check to be retrieved efficiently in the future. However, if you have existing checks with the same `name` property, they will not be managed, since they lack this tag. You can easily address this issue one of two ways:

###### Delete existing checks and let Puppet create new ones
This is easy and guaranteed to work. However you'll also lose your historical uptime data, so it's not ideal.

###### Update existing checks with the tag
A second approach is to tag existing resources with a hashed tag exactly the way that `autotag => true` would. As such, there is another possible parameter, introduced in [0.6.0](https://github.com/cwells/puppet-pingdom/releases/tag/0.6.0): `autotag => 'bootstrap'`. Setting `autotag` to `bootstrap` tells the module to create the hash tag for the check, but not to filter queries using the tag. This means that if your check in Puppet is named the same as the check in Pingdom, this module will locate and update them. Once all the checks are updated, just set `autotag => true` (or remove the line, since `true` is the default).

```puppet
$checkname = "http://domain.com/health"
$hashtag = sha1($checkname)[0,5]
pingdom_check { $checkname:
    ensure => present,
    url    => $checkname,
    tags => ['http', $hashtag]
}
```

Note that prior to 0.6.0, `autofilter` is `false` by default. The default is `true` since 0.6.0.

---

**Attention:**
The information below is still relevant, although the solutions outlined in it have been subsumed into the `autofilter` feature. You don't need to worry about this unless you plan on disabling `autofilter` (not recommended) or just want to know more about why it's such a necessary feature. 

### The importance of `filter_tags`
[0.4.2](https://github.com/cwells/puppet-pingdom/releases/tag/0.4.2) introduced an important new parameter, `filter_tags => []`. This parameter is a list of tags that restrict API queries to only return resources tagged with a tag from this list. The reason this is such an important feature is that it can _vastly_ reduce the amount of traffic being sent from the API as well as the amount of data that must be processed inside the module. Without this feature, _every_ resource will request an HTTP payload containing the _entire_ list of every check in your account. If you have more than a few checks, this will impact the length of your Puppet run and consume excessive resources.

The key thing to know here is that the Pingdom API doesn't offer a search feature. Instead you must request a list of checks and search it yourself. You can either get all checks, or a subset filtered by tags. Our goal here is to get that list as short as possible by using tag filters.

In addition to enhancing performance, this feature also provides guardrails to help ensure that only the right checks are being manipulated (remember, Pingdom doesn't prevent you from creating checks with duplicate names, even though Puppet ensures uniqueness in the catalog). 

`filter_tags` helps ensure that Puppet is only requesting information about the resources you need it to.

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
This will cause Puppet to only create and request checks that are tagged 'puppet-managed'. This will eliminate any manually created checks from our queries.
However, this won't scale very well if all your hosts are tagged with the same tag. We need some way to reduce the scope of the API query. The first thought is multiple tags, e.g. `filter_tags => ['puppet-managed', 'us-west-2', 'production']`. This would be the perfect solution.

Unfortunately, the `filter_tags` parameter doesn't work _quite_ like one would hope. Tags are joined with `or` logic rather than `and`. This means that `filter_tags => ['foo', 'bar']` will affect resources tagged 'foo' _or_ 'bar'. As such, the obvious strategy of using an increasing number of tags to narrow results won't work (in fact, the opposite is true).

A few tagging strategies come to mind:

###### 1. Keep it simple
If you have a small number of checks and can group hosts together in a logical way that allows for simple tagging, then just do that:

```puppet
$region = 'us-west-2'
Pingdom_check {
    filter_tags => [$region],
    tags        => [$region]
}

pingdom_check { "http://${facts['fqdn]}/check":
    type => 'http',
    url  => "http://${facts['fqdn]}/check"
}
```

###### 2. Composite tags 
For example, `filter_tags => ['puppet-managed_us-west-2_production']`). Pretty nasty, and seems likely to violate tag-length limits, let's move on.

###### 3. Hashed tags
If you have hundreds or thousands of checks to manage (or just want things to be as efficient as possible), tag each check with quasi-unique value, and then specify `filter_tags` on each check with the same hash, e.g.: 

```puppet
$filter_tag = sha1($facts['fqdn'])[0,7]

pingdom_check { "http://${facts['fqdn]}/check":
    type        => 'http',
    url         => "http://${facts['fqdn]}/check",
    tags        => [ $filter_tag, 'http' ],
    filter_tags => [ $filter_tag ]
}

pingdom_check { "dns://${facts['fqdn]}":
    type        => 'dns',
    host        => "${facts['fqdn']}",
    expectedip  => '1.2.3.4',
    nameserver  => '8.8.8.8',
    tags        => [ $filter_tag, 'dns' ],
    filter_tags => [ $filter_tag ]
}
```

This would limit the query results to resources tagged with the sha1-encoded version of `$facts['fqdn']` (which would presumably only be a few checks).

See also [this issue](https://github.com/cwells/puppet-pingdom/issues/13), which tracks a potential solution to this problem.