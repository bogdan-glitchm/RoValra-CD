---
title: Adding yourself as a Contributor
comments: true
tags:
    - Credit
    - Contributors
---

To add yourself as a contributor, simply go into `content/core/configs/userIds.js` and add your Roblox user id and your gh username!

``` js title='content/core/configs/userIds.js' linenums='1'
export const CONTRIBUTOR_USER_IDS = [
    '4489102289', // v6u1
    '8345351117', // Zed128
    '546872490', // Kanibal02
    '48255812', // aliceenight
    '7982684834', // qborder
    '126448532', // steinann
    '1564574922', // bogdan-glitchm
    '587159802', // zoinbase
    '193520242', // tigodev1
    '2615068449', // lolct
    '10646979010', // rav4
    '9502859424', // moowi1337
    '3602693727', // nxvixz
    '422540285', // RRedshift
    '4866259395', // cam
    '650766686', // auggeeo
    '146089324', // WoozyNate
    ...
    '0000000000', // ghost
    'Roblox UID', // your_gh_username
];
```

Then, add yourself as a contributor to a feature by adding your user ID as a string to the `contributors` key in the feature's setting (as mentioned in CONTRIBUTING.md).

!!! tip "Does your feature not have a setting?"
    If the feature you made or significantly contributed to does not have a setting, you can add your contributions to the `otherContributions.ts` file, following the model set by the existing entries.
    
    You will need to include a title and description for your contribution into the English locale file, as `otherContributions.ts` uses locale keys.
