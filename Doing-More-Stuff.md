Our app is now able to perform a basic set of functions but it is far from being ready for deployment in the wilderness of “Hello World!”-craving enthusiasts. Let’s look at some other real world scenarios.

*If you don’t know what I’m on about, check the [“Getting Started” guide](https://github.com/thecatalinstan/Criollo/wiki/Getting-Started).*

## Serving Static Files from a Directory

It is conceivable that you will need to serve a file from disk at some point.

```objective-c
- (void)mount:(NSString *)path directoryAtPath:(NSString *)directoryPath options:(CRStaticDirectoryServingOptions)options;
```

This method allows “mounting” directories as static file serving  points. The `options` parameter is an bitwise-or’ed list of [`CRStaticDirectoryServingOptions`](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRTypes.h#L17-L22) values.

- `CRStaticDirectoryServingOptionsCacheFiles` - use the OS’s disk cache when serving files. (this only applies to files smaller that 512K).
- `CRStaticDirectoryServingOptionsFollowSymlinks` - follow symbolic-links.
- `CRStaticDirectoryServingOptionsAutoIndex` - generates a clickable HTML index of the directory’s contents.
- `CRStaticDirectoryServingOptionsAutoIndexShowHidden` - show hidden files in the auto-generated index.

### Mounting the Directory

We will add a route that serves everything in the current user’s home directory as an auto-generated index, with caching. We’ll add this block before the logging block, in order to give it a chance to set the response headers before we try to log them.

```objective-c
[self.server mount:@"/pub" directoryAtPath:@"~" options:CRStaticDirectoryServingOptionsCacheFiles|CRStaticDirectoryServingOptionsAutoIndex];
```

You should be able to see the file list at [http://localhost:10781/pub](http://localhost:10781/pub).

#### CRStaticDirectoryManager

The class responsible for serving the files is [`CRStaticDirectoryManager`](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRStaticDirectoryManager.h). 

Static files **under [512K](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRStaticDirectoryManager.m#L22)** are read entirely in memory - using or not the OS disk cache, depending on the `CRStaticDirectoryServingOptionsCacheFiles` flag - synchronously within the same context of the route blocks.

Static files **over that threshold** are read in chunks using the [Dispatch I/O Channel API](https://developer.apple.com/library/ios/documentation/Performance/Reference/GCD_libdispatch_Ref/#//apple_ref/doc/uid/TP40008079-CH2-SW73) on a completely separate queue. `CRStaticDirectoryManager`’s route block will call its `completionHandler()` as soon as the I/O channel has been opened and the reading has been queued. In our case, if you are serving a large file, the logging block will be executed before the reading of the file is completed. 

### MIME-Type Hinting

`CRStaticDirectoryManager` uses [`CRMimeTypeHelper`](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRMimeTypeHelper.h) in order to determine the value of the `Content-type` [HTTP header](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.17). It uses the files [UTI](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRMimeTypeHelper.m#L56-L86) in order to determine the appropriate value. 

While this algorithm is evolving, you may also specify an explicit value you want to set for a specific extension. 

Let’s specify that `.nfo` files will have the `Content-Type` HTTP header set to `text/plain; charset-utf-8`.

```objective-c
[[CRMimeTypeHelper sharedHelper] setMimeType:@"text/plain; charset=utf-8" forExtension:@"nfo"];
```

## Serving a Single Static File

*(to be continued)*

## Cookies

Criollo uses [`NSHTTPCookie`](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSHTTPCookie_Class/) class to encapsulate HTTP cookies.   Criollo adds a [category](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/Extensions/NSHTTPCookie%2BCriollo.h) to the `NSHTTPCookie` class, that defines the method `responseHeaderFieldsWithCookies:` in order to create the appropriate response headers.

Criollo manages the cookie store for you, so you don’t have to worry about persisting, deleting expired cookies, etc.

We will create two cookies.
- a session cookie called `session`, which will contain a UUID
- a long lived cookie called `token`, which will expire a long way into the future

For simplicity, we will add this code to the block that sets the `Server` HTTP header.

```objective-c
if ( !request.cookies[@"session"] ) {
	[response setCookie:@"session" value:[NSUUID UUID].UUIDString path:@"/" expires:nil domain:nil secure:NO];
}
[response setCookie:@"token" value:[NSUUID UUID].UUIDString path:@"/" expires:[NSDate distantFuture] domain:nil secure:NO];
```

The [`CRRequest`](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRRequest.h#L34) and [`CRResponse`](https://github.com/thecatalinstan/Criollo/blob/master/Criollo/Source/CRResponse.h#L31-L32) cookie APIs are straight-forward.

```objective-c
@property (nonatomic, readonly, nonnull) NSDictionary<NSString *, NSString *> * cookies;
```

```objective-c
- (void)setCookie:(nonnull NSHTTPCookie *)cookie;
- (nonnull NSHTTPCookie*)setCookie:(nonnull NSString *)name value:(nonnull NSString *)value path:(nonnull NSString *)path expires:(nullable NSDate *)expires domain:(nullable NSString *)domain secure:(BOOL)secure;
```

## Setting up a Route Controller

*(to be continued)*

## Setting up a View Controller

*(to be continued)*

## Logging and CRServerDelegate

*(to be continued)*

## Clean Start and Shutdown

*(to be continued)*