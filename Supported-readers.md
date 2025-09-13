# Smart card reader feature matrix
A few contactless USB CCID smart card readers have been tested and different features are available:

| Reader                              | USB ID      |Type 2 tags | Type 4 tags | Emulation | Comments |
|:------------------------------------|:------------|:------------|:------------|:----------|:---------|
| **`ACR 1252U-M1`**                  | `072f:223b`   | YES         | YES         | YES       | note #1; Emulation requires ACS driver; [manufacturer](https://www.acs.com.hk/en/products/342/acr1252u-usb-nfc-reader-iii-nfc-forum-certified-reader/) |
| `ACR 1252U-DOT` (`1252U-M2`)        | `072f:223e`   | YES         | YES         | YES       | note #1; Emulation requires ACS driver; [shop](https://www.smartcardfocus.com/shop/ilp/id~841/acr1252u-dot-contactless-reader/p/index.shtml) |
| `ACR 1255U-J1`                      | `072f:223f`   | YES         | YES         | no        | note #1; [manufacturer](https://www.acs.com.hk/en/products/403/acr1255u-j1-acs-secure-bluetooth®-nfc-reader/)|
| `ACR 1552U`                         | `0723:2303`   | YES         | YES         | tbd       | note #1; Emulation requires ACS driver; [manufacturer](https://www.acs.com.hk/en/products/575/acr1552u-usb-nfc-reader-iv/)|
| `Circle CIR315`                     | `31aa:3001`   | YES (wip)   | YES (wip)   | tbd?      | note #1; [manufacturer](https://www.abcircle.com/en/product/4/CIR315A/contactless-smart-card-reader/) |
| `Feitian R502-CL`                   | `096e:0608`   | YES         | YES         | no        | note #1; note #2; [manufacturer/shop](https://shop.ftsafe.us/products/r502)|
| **`Identiv uTrust 3700 F`**         | `04e6:5790`   | YES         | YES         | no        | note #1; [manufacturer](https://www.identiv.com/products/logical-access-control/smart-card-readers-writers/contactless-smart-card-readers-writers/3700f)|
| `HID OMNIKEY 5022 CL`               | `076b:5022`   | YES         | YES         | no        | note #1; [manufacturer](https://www.hidglobal.com/products/omnikey-5022-reader) |
| `HID OMNIKEY 5023 CL`               | `076b:5023`   | no?         | YES         | no        | note #1; [manufacturer](https://www.hidglobal.com/products/omnikey-5023-reader) |
| `PC/SC (USB-CCID)` (others)         | `N/A`         | maybe       | YES         | no        | note #1 |
| ~`ACR 122U`~                        | ~`072f:2200`~   | ~sometimes~   | ~sometimes~   | ~no~        | DO NOT USE! [ref#1](https://www.acs.com.hk/en/press-release/2266/advanced-card-systems-ltd.-declaration-against-counterfeit-acr122u-nfc-readers/), [ref#2](https://ccid.apdu.fr/ccid/unsupported.html#0x072F0x2200) |

PC/SC v2.01 readers with given tag technology support should work

1. Works with operating system CCID driver (no driver installation needed)
2. Feitian reader does not power down the chip after inactivity. Leaving a card on the reader for extended time can cause a heated up chip, which may result in unwanted consequences.
3. ACR122U - just say no.

----

- Type 2 tags are the likes of NXP NTAG
- Type 4 tags are the likes of Fidesmo Links

Please consult [@LudovicRousseau](https://github.com/LudovicRousseau)'s CCID driver documentation at https://ccid.apdu.fr, especially https://ccid.apdu.fr/select_readers/?features=contactless