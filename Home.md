# Discussion of the Pingdom API
## Issues
1. Properties aren't mapped one-to-one between GET and POST/PUT. This means that we have to use custom getters/setters to map the data. Because of this, we can't use `mk_resource_methods`, because apparently that is an exclusive proposition. We can either use `mk_resource_methods` _or_ have custom getters/setters, but not both. As such, the provider code is much more verbose than it could be.
2. The users API returns 403 Forbidden.
3. The teams API returns 403 Forbidden.
4. Some parts of the check API require a list of userids. Because of (2), we can't obtain that list.

## Update
It turns out that API 2.1 isn't actually released yet, although parts of it work (hence the 403 Forbidden errors). As such, moving back to 2.0 API, which also requires using the legacy notification framework.
