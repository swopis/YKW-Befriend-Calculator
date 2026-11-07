# Non-Befriend Streak Encounters
In Yo-kai Watch 3, when fighting one of the following encounter, the game saves in the corresponding byte flag how often the befriend did not succeed. Then a bonus is added.
These encounters have a battle rule with `4` in the first variable and `2` in the second to last. In the last variable the Byte Flag ID is stored.

| Encount ID | Yo-kai 1        | Yo-kai 2      | Yo-kai 3      | Byte Flag  |
| ---------- | --------------- | ------------- | ------------- | ---------- |
| 0xE8A7DDA4 | Jurojin         | -             | -             | 0x74DE9DCD |
| 0x73369FB2 | Hotei           | -             | -             | 0x7D68D1E6 |
| 0x80454A40 | Teducator       | -             | -             | 0xFA177504 |
| 0xF73AFEB0 | Bishamonten     | -             | -             | 0x03D9AD5B |
| 0xFE2B6220 | King Jibanyan   | -             | -             | 0xC53C174C |
| 0x6CABBCA6 | Benzaiten       | -             | -             | 0x0A6FE170 |
| 0xE1922B80 | City Licker     | -             | -             | 0x1374D031 |
| 0xAC134D87 | Komajiro Ten    | -             | -             | 0x4243B3AE |
| 0x630D2414 | Jiban. Liu Bei  | Koma. Sun Ce  | Usa. Zhongda  | 0x5C3546F6 |
| 0xDACF27D5 | Wondernyan      | -             | -             | 0xDB4AE214 |
| 0x44A94FB2 | Jibanyan S      | -             | -             | 0x1E69D0FB |
| 0x87E5A645 | Indiana Jaws    | -             | -             | 0x9E7BB000 |
| 0x3B8C5CAE | Qn. Usapyon     | -             | -             | 0x55830ADD |
| 0x2D382B1E | Sushinyan       | -             | -             | 0x2B327660 |
| 0x5AFC46D5 | Usapyon B       | -             | -             | 0xC251D355 |
| 0xFA0475AE | Hover. Cao Cao  | Whi. Kongming | Orcanos Lu Bu | 0x6473E0A7 |
| 0xF41839B2 | Jibanyan T      | -             | -             | 0x1AC29C1A |
| 0xF6E93FC3 | Big Fish        | -             | -             | 0x190414E2 |
| 0x45E274CE | Platinos        | -             | -             | 0xDC27260D |
| 0xEC9665BB | Jibanyan B      | -             | -             | 0x2C5FB279 |
| 0xBE0931A7 | Tofupyon        | -             | -             | 0xFD7AB11D |
| 0x1C266308 | Lunie           | -             | -             | 0xF70A75CE |
| 0x71AE8C1E | Jurojin         | -             | -             | 0x74DE9DCD |
| 0x1A097138 | DON-CHAN        | DON-CHAN      | DON-CHAN      | 0x0D022569 |
| 0x17DA5B69 | Flash T. Cash   | -             | -             | 0x3B9F0B0A |
| 0x7BCE32F8 | Komajiro S      | -             | -             | 0xF067B1D7 |
| 0xEA3FCE08 | Hotei           | -             | -             | 0x7D68D1E6 |
| 0x6E33AF0A | Bishamonten     | -             | -             | 0x03D9AD5B |
| 0x84EB41D0 | J. Ne-Sais-Quoi | -             | -             | 0x3F3447EB |
| 0x95CF5872 | Wobblenyan      | -             | -             | 0x452E77B7 |
| 0x69B47309 | Miss Teri       | -             | -             | 0xE30C4445 |
| 0x9BF573CB | T. Energison    | -             | -             | 0x67B5685F |
| 0xF5A2ED1C | Benzaiten       | -             | -             | 0x0A6FE170 |
| 0xA56F7CAF | Daikokuten      | -             | -             | 0x9366B0CA |
| 0x7D075043 | Terminyanator   | -             | -             | 0x940B74D3 |
| 0x263241F4 | Gabby           | -             | -             | 0x631E24BE |
| 0xA42742EF | Wibblekoma      | -             | -             | 0x32294721 |
| 0xBAF25FBB | Fukurokuju      | -             | -             | 0x14191428 |
| 0xE435937F | Nyanses II      | -             | -             | 0xE97C8096 |
| 0x21631DAD | Ebisu           | -             | -             | 0xE461805C |
| 0x1C774A38 | Columbakat      | -             | -             | 0x7075D12C |
| 0x013F05E9 | Starwin         | -             | -             | 0x10B258C9 |
| 0x0A644633 | Acenyan         | -             | -             | 0x35448338 |
| 0xDD7E7F26 | Komasan B       | -             | -             | 0xB556E3C3 |
| 0x740A6E53 | Last Nyanmurai  | -             | -             | 0xAB20169B |
| 0x99555C8A | Frogetmenot     | -             | -             | 0x7A0515FF |
| 0x9DFB571A | Jackomasan      | -             | -             | 0x22843A4B |
| 0x38446BA7 | Eggcelency      | -             | -             | 0x6E032474 |
| 0x2192ADF1 | Zomboy          | -             | -             | 0x0772E1BA |
| 0x8B4F20AA | Tempurasan      | -             | -             | 0xB23B27DA |
| 0x46AE1B48 | Komasan S       | -             | -             | 0x87608141 |
| 0x4F045EE3 | Hovernyan S     | -             | -             | 0x8A7D818B |
| 0x526F3206 | Komasan T       | -             | -             | 0x6DC5AC8C |
| 0x509E3477 | Alpina          | -             | -             | 0x800D4558 |
| 0xE3957F7A | Koma Star       | -             | -             | 0x4C983B9C |
| 0xB1AD50DD | Gentlemutt      | -             | -             | 0x8D104592 |
| 0x3C662D15 | Daikokuten      | -             | -             | 0x9366B0CA |
| 0xFC2C36DA | Josper          | -             | -             | 0xAC4DD282 |
| 0x23FB0E01 | Fukurokuju      | -             | -             | 0x14191428 |
| 0xB86A4C17 | Ebisu           | -             | -             | 0xE461805C |
