# AMADocRfid

NFC chip reading provider for TRNSDK. Reads electronic travel documents (eMRTD) through the device's NFC reader and returns them as `AMADocModel` documents.

## Requirements

- iOS 15.0+
- Xcode 26.2+ with a Swift 6.2 toolchain
- A device with NFC; add the NFC entitlement and the ICAO application identifiers to your app
- Depends on [AMANFCPassportReader](https://github.com/vbmobile/AMANFCPassportReader) and [AMADocModel](https://github.com/vbmobile/AMADocModel), resolved automatically

## Installation

Add the package to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/vbmobile/AMADocRfid", .upToNextMinor(from: "4.4.0"))
]
```

Then add the `AMADocRFIDReadiOS` product to your target:

```swift
.product(name: "AMADocRFIDReadiOS", package: "AMADocRfid")
```

In Xcode, use **File > Add Package Dependencies** with the repository URL above. Use the provider version that matches your TRNSDK release; the compatible versions are listed in the TRN documentation.

## License

See [LICENSE.md](LICENSE.md) for details. Copyright Vision-Box S.A.
