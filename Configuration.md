# Version 9 & 10
_This content is also available in [the readme](https://github.com/Infocaster/UrlTracker/blob/v9/main/README.md)_

The URL Tracker exposes some configurations in the appsettings.json file. All configurations are optional. A complete configuration may look like this:
```json
{
    "UrlTracker": {
        "IsDisabled": false,
        "IsTrackingDisabled": false,
        "LoggingEnabled": false,
        "IsNotFoundTrackingDisabled": false,
        "AppendPortNumber": false,
        "HasDomainOnChildNode": false,
        "CacheRegexRedirects": true,
        "InterceptSlidingCacheMinutes": 2880,
        "MaxCachedIntercepts": 5000,
        "EnableInterceptCaching": true,
        "BlockedUrlsList": []
    }
}
```

## IsDisabled
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to completely disable the URL Tracker. The URL Tracker will not intercept any requests nor track any content updates

## IsTrackingDisabled
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to disable tracking of content changes. The URL Tracker will not automatically create redirects when content is updated

## IsNotFoundTrackingDisabled
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to disable tracking of Not Found responses.

## EnableLogging
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to allow the URL Tracker to write logs to the Umbraco native logger. Most logs from the URL Tracker are written at Debug or Verbose level.

## AppendPortNumber
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to add a port number behind the host component of a redirect url. This setting is ignored when the application is hosted on the default port 80.

## HasDomainOnChildNode
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` if your website has domains configured on pages that are not in the root of the website.

## CacheRegexRedirects
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `true`  | Set this value to `false` to disable caching of regex redirects. By default, all regex redirects are cached in memory to improve performance.

## InterceptSlidingCacheMinutes
| Type | Default | Description |
|:-----|:--------|:------------|
| int? | `2880`  | Set this value to the time in minutes that all redirects should be cached. By default, all redirects are cached for 2 days. Set to `null` to cache indefinitely.

## MaxCachedIntercepts
| Type | Default | Description |
|:-----|:--------|:------------|
| long | `5000`  | Set this value to the amount of intercepts that should be cached by the URL Tracker. This not only includes redirects, but also 200 OK responses, 410 GONE responses and 404 NOT FOUND responses.

## EnableInterceptCaching
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `true`  | Set this value to `false` to completely disable redirect caching.

## BlockedUrlsList

| Type | Default | Description |
|:-----|:--------|:------------|
| List<string> | empty  | Add values to this list that should be ignored in the UrlTracker. This is done to enable the developer to prevent the UrlTracker from getting clogged by "spam" from crawlers like wpadmin or other urls that can be bothersome without needing the content editor to add ignores. The filter for the urls in this list use a .Contains method, this means that it is not needed to fill in entire urls. We recommend using paths e.g. "this-is-an-ignored-url".
***

# Version 5
_This content is also available in [the readme](https://github.com/Infocaster/UrlTracker/blob/v5/main/README.md)_

After installation, the URL Tracker will have added several configurations in your Web.config file in the AppSettings section:

```xml
<add key="urlTracker:disabled" value="false" />
<add key="urlTracker:trackingDisabled" value="false" />
<add key="urlTracker:notFoundTrackingDisabled" value="false" />
<add key="urlTracker:enableLogging" value="false" />
<add key="urlTracker:appendPortNumber" value="false" />
<add key="urlTracker:hasDomainOnChildNode" value="false" />
<add key="urlTracker:maxCachedIntercepts" value="5000" />
<add key="urlTracker:cacheRegexRedirects" value="true" />
<add key="urlTracker:interceptSlidingCacheMinutes" value="2880" />
<add key="urlTracker:enableInterceptCaching" value="true" />
```

## urlTracker:disabled
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to completely disable the URL Tracker. The URL Tracker will not intercept any requests nor track any content updates

## urlTracker:trackingDisabled
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to disable tracking of content changes. The URL Tracker will not automatically create redirects when content is updated

## urlTracker:notFoundTrackingDisabled
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to disable tracking of Not Found responses.

## urlTracker:enableLogging
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to allow the URL Tracker to write logs to the Umbraco native logger. Most logs from the URL Tracker are written at Debug or Verbose level.

## urlTracker:appendPortNumber
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` to add a port number behind the host component of a redirect url. This setting is ignored when the application is hosted on the default port 80.

## urlTracker:hasDomainOnChildNode
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `false` | Set this value to `true` if your website has domains configured on pages that are not in the root of the website.

## urlTracker:cacheRegexRedirects
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `true`  | Set this value to `false` to disable caching of regex redirects. By default, all regex redirects are cached in memory to improve performance.

## urlTracker:interceptSlidingCacheMinutes
| Type | Default | Description |
|:-----|:--------|:------------|
| int? | `2880`  | Set this value to the time in minutes that all redirects should be cached. By default, all redirects are cached for 2 days. Set to `null` to cache indefinitely.

## urlTracker:maxCachedIntercepts
| Type | Default | Description |
|:-----|:--------|:------------|
| long | `5000`  | Set this value to the amount of intercepts that should be cached by the URL Tracker. This not only includes redirects, but also 200 OK responses, 410 GONE responses and 404 NOT FOUND responses.

## urlTracker:enableInterceptCaching
| Type | Default | Description |
|:-----|:--------|:------------|
| bool | `true`  | Set this value to `false` to completely disable redirect caching.

_Continue on to learn [how to extend the URL Tracker](./Extending#version-5)._

<a href="https://infocaster.net">
<img align="right" height="200" src="https://raw.githubusercontent.com/Infocaster/.github/main/assets/Infocaster_Corner.png">
</a>