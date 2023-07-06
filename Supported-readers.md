# Smart card reader feature matrix
A few contactless USB CCID smart card readers have been tested and different features are available:

| Reader                            | USB ID      |Type 2 tags | Type 4 tags | Emulation | Comments |
|:----------------------------------|:------------|:------------|:------------|:----------|:---------|
| ACR 1252U-M1                      | 072f:223b   | YES         | YES         | YES       | Requires ACS driver |
| ACR 1252U-M2                      | 072f:223e   | YES         | YES         | YES       | Requires ACS driver |
| ACR 1255U-J1                      | 072f:223f   | no          | YES         | no        | |
| Feitian R502-CL                   | 096e:0608   | YES         | YES         | no        | |
| Identiv uTrust 3700 F             | 04e6:5790   | [planned (#2)](https://github.com/martinpaljak/NFC4PC/issues/2)     | YES         | planned   | |
| HID OMNIKEY 5023                  | 076b:5023   | no          | YES         | no        | Works with operating system CCID driver |
| Other PC/SC (CCID-USB) reader.    | N/A         | maybe/no    | YES         | no        | Works with operating system CCID driver |
| ~ACR 122U~                        | 072f:2200   | sometimes   | sometimes   | no        | DO NOT USE! [ref#1](https://www.acs.com.hk/en/press-release/2266/advanced-card-systems-ltd.-declaration-against-counterfeit-acr122u-nfc-readers/), [ref#2](https://ccid.apdu.fr/ccid/unsupported.html#0x072F0x2200) |

----
- Type 2 tags are the likes of NXP NTAG2XX
- Type 4 tags are the likes of Fidesmo Links

Please consult [@LudovicRousseau](https://github.com/LudovicRousseau)'s CCID driver documentation at https://ccid.apdu.fr, especially https://ccid.apdu.fr/select_readers/?features=contactless