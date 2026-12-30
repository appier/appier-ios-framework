# AppierFramework

[![CI Status](https://img.shields.io/travis/appier/AppierFramework.svg?style=flat)](https://travis-ci.org/appier/AppierFramework)
[![Version](https://img.shields.io/github/v/release/appier/appier-ios-framework?style=flat)](https://github.com/appier/appier-ios-framework/releases)
[![License](https://img.shields.io/github/license/appier/appier-ios-framework?style=flat)](LICENSE)

## Requirements

iOS 13.0 or later (AppierFramework 8.12.0 and later).

## Installation

### Swift Package Manager

1. In Xcode, select **File > Add Package Dependencies...**.
2. Enter the repository URL:

   ```
   https://github.com/appier/appier-ios-framework.git
   ```

3. Set the dependency rule to **Up to Next Major Version** with `8.12.0`.
4. Add `AppierFramework` to your app target. If your app has notification
   extensions, add `AppierExtensionFramework` to the extension targets.

### Manual download

Download `AppierFramework.zip` from the
[latest release](https://github.com/appier/appier-ios-framework/releases/latest) page. It contains
`Appier.xcframework` for your app target and `AppierExtension.xcframework` for your
notification extension targets.

For the full setup steps, see
[Installing the iOS SDK](https://docs.aiqua.appier.com/docs/installing-the-appier-ios-sdk-v2).

### CocoaPods

New versions are no longer published to CocoaPods. The last version available there is
8.11.3. To get 8.12.0 or later, remove `AppierFramework` and `AppierExtensionFramework`
from your Podfile, run `pod install`, and use one of the methods above.

## Author

Appier Inc., shiv.raj@appier.com

## License

Appier is available under the MIT license. See the LICENSE file for more info.

## Documentation

Refer to [Appier's Documentations](https://docs.aiqua.appier.com)

Website: https://www.appier.com