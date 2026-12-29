# Browser cache content survey and Hotfile follow-up

Scope: [XP Media Center and Windows 7 FaceBooK Edition](ntfs-survey.md). The images were read by byte ranges without booting them. NTFS data runs were mapped through the VDI and VHD allocation tables. Only aggregate findings are published.

## Results

| Image | Candidate | Files checked | Bytes |
|---|---|---:|---:|
| Windows XP | index.dat | 21 | 824091 |
| Windows 7 | index.dat | 13 | 1114112 |
| Windows 7 | cache.dat | 1 | 80448 |
| Windows XP | Firefox cache2 entries | 42 | 1369964 |

33 index.dat files had a Client UrlCache header. No URL records were detected at 128-byte boundaries. One XP index.dat and the Windows 7 cache.dat are filename candidates only. Their formats were not established. Firefox entries contained HTTP markers.

Searches covered byte strings and UTF-16LE text for Playfish, Country Story, game/farm/, the historical CloudFront identifier, numeric Farm SWF versions, both Hotfile identifiers and [the seven priority BIN filenames](client-2.52.8.md). No target was detected. The search did not cover deleted sectors, compressed or encrypted payloads, browser history databases or every possible cache format. The file record parser can miss records at block boundaries.

## Hotfile

The [2010 blog](https://mrfarmville.blogspot.com/2010/05/seeds-cheat-for-country-story.html?m=0) refers to a modified itemConfig.bin. No verified mirror surfaced for 42708925 or 20fc7ba. The [landing page replay](https://web.archive.org/web/20100517135949/http://hotfile.com:80/dl/42708925/20fc7ba/itemConfig.bin.html) again returned HTTP 429. Internet Archive metadata returned no results for the identifiers or filename. Arquivo.pt full-text search returned seven unrelated matches for the numeric ID and none for the short code. Common Crawl CDX blocks covering com,hotfile)/dl/42708925/ in 2009-2010, 2012, 2013-20, 2013-48 and 2014-10 contained no matching record. These are targeted checks and cannot establish that the file is lost.
