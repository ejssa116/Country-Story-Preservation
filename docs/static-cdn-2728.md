# Country Story — version 2.72.8 and the static CDN

On [4 April 2010](https://free2sw4u.blogspot.com/2010/03/hotel-city-crazy-coins-via-fiddler.html?showComment=1270354325084#c6056294951761413640), a reader explicitly identified two Country Story requests in the comments on a Hotel City post.

- `http://static-cdn.playfish.com/game/farm/res/res_2.72.8/res/bin/shopItem.bin`
- `http://static-cdn.playfish.com/game/farm/res/res_2.72.8/res/bin/levelReward.bin`

The repeated res directories appear in the source. Compare the [November 2009 path](https://free2sw4u.blogspot.com/2009/11/country-story-get-all-trophy.html?showComment=1257070917065#c5743214658709546597) for 2.52.8. No file contents were recovered. There is no evidence here that shopItem.bin replaced itemConfig.bin, or that shopItem.bin existed in 2.52.8.

## Kai

A scan of 12,820 public comments on fREE2SW4U identified 16 entries linked to the same Blogger account, including a removed comment. On [17 April](https://free2sw4u.blogspot.com/2010/04/restaurant-city-old-items-reappear.html?showComment=1271509212777#c1114141693261566904) Kai asked for a CS equivalent to the older items feature. On [26 May](https://free2sw4u.blogspot.com/2010/05/country-story-old-items-database.html?showComment=1274809303062#c3596207424663657515) Kai identified the published modification as their own. On [12 August](https://free2sw4u.blogspot.com/2010/08/restaurant-city-0325-database.html?showComment=1281624661822#c7472995964390643311) Kai reported no longer seeing the database in Fiddler and asked whether it had moved to the server. No architectural change is established by this question.

## OldX3

Reviewed the 752 remaining pages from the 780-entry sitemap. [Pet Society New Items](https://oldx3.blogspot.com/2010/05/pet-society-new-items.html) credits JT for shopMarket2106.dat. The same initials appear in the [2.75.6.1](https://oldx3.blogspot.com/2010/05/country-story-seeds-cheat-ver27561.html) and [2.77.5](https://oldx3.blogspot.com/2010/05/country-story-seeds-cheat-ver2775.html) posts. Identity across projects remains unconfirmed. The [BinaryReader.air listing](https://oldx3.blogspot.com/2010/05/nofil2000-pet-society-restaurant-city.html) explicitly credits Nofil2000 and mentions Country Story.

## Retrieval limits

Arquivo.pt returned zero matches for 35 legacy or mirror URLs and 36 CDN paths, of which only the two listed above are directly attested in the 2.72.8 comment. Common Crawl index range checks returned no matching records in 41 prefix/collection pairs. Wayback Availability failed with HTTP 502, including on retries for the two attested URLs, Ziddu 10014146, SendSpace hpca8r and FreakShare 89ap7r68. This does not establish that the captures are absent.
