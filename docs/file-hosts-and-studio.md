# File hosting records and Beijing studio sources

## Wayback checks

The Wayback availability API returned three snapshots for eleven historical URLs. Inspection of the HTML and CDX records found the following.

| Record | Evidence |
| --- | --- |
| [Hotfile, May 17, 2010](https://web.archive.org/web/20100517135949/http://hotfile.com:80/dl/42708925/20fc7ba/itemConfig.bin.html) | The page says itemConfig.bin and displays 0 MB. The byte count is unknown. A [player blog](https://mrfarmville.blogspot.com/2010/05/seeds-cheat-for-country-story.html?m=0) linked this upload in a modification guide. It cannot authenticate the original configuration. |
| [MediaFire, August 19, 2011 at 04:54 UTC](https://web.archive.org/web/20110819045447/http://www.mediafire.com/?lyygi32zgn0) | Maintenance page at 87%. The [blog index](https://free2sw4u.blogspot.com/search/label/Country%20Story) associates the ID with Country-Story-Old-Items.zip and a modified configuration. The snapshot itself gives no filename. |
| [MediaFire, August 19, 2011 at 09:05 UTC](https://web.archive.org/web/20110819090547/http://www.mediafire.com/?wokytwdzozy) | Page lists nofil2000CSgifts.zip, 480.12 KB. Contents unverified. |

Each lookup returned one distinct HTML digest for the corresponding page or Hotfile path prefix. None returned the binary. Separate download hosts may have been used.

No snapshot was returned for MediaFire IDs mouemzwqumx, 2yuxdejzi0m, tdrmweylzjm, m2v2okogzyu, tnzumyxrn20, vdnez42zmz2, zmdmtmm0zzy or download.php?rtlzdoldzzv. The last five came from PTT posts on [an AutoHotKey utility](https://www.ptt.cc/man/Facebook/D742/D81B/DCAA/DEFA/DEE8/M.1259612448.A.4DF.html) and farming spreadsheets.

An Internet Archive metadata search combining MegaUpload with Country Story, itemConfig.bin, achievement.bin or Country-Story-Old-Items returned zero matches. No verified MegaUpload ID was available for a direct lookup. A Wayback CDX search for SWF and BIN URLs under farm.game.playfish.com also returned no records. Neither query covers all possible CDN aliases.

## Studio and conferences

[2010 reporting](https://www.gamedeveloper.com/game-platforms/gdc-china-playfish-on-metrics-vs-intuition) identifies Andrew Mo as Beijing product director at the GDC China Social Games Summit. [A 2012 interview](https://www.independent.co.uk/games/simcity-social-interview-with-playfish-s-andrew-mo-7918157.html) names him as Beijing general manager. The engine discussion concerns SimCity Social. [Chi Chan](https://www.chichanart.com/simcity-social) documents UI/UX consulting on that game. Neither source identifies a Country Story role.

[GMGC 2013 coverage](https://games.sina.cn/mg/in/2013-05-07/detail-iavxeafr2706818.d.html) and [TFC annual meeting coverage](https://games.sina.com.cn/y/n/2014-01-16/1700759126.shtml) yielded no direct project evidence. These reports are partial. A separate event titled China Social Game Summit remains unverified.

[Related Beijing research](beijing-research.md)

## Microsoft links and third-party utilities

The [Country Story blog index](https://free2sw4u.blogspot.com/search/label/Country%20Story) and historical posts supplied ten related Microsoft URLs. Wayback availability returned no snapshot for these exact HTTP links. HTTPS GET checks returned 404 for nine SkyDrive pages (Country-Story-Old-Items, nofil2000CSgifts and seven CS-Cheat releases dated January 7, 15, 28, February 4, 12, March 25 and April 1, 2010). The June 29 Office Live link led to generic Microsoft 365 HTML. HEAD responses alone misleadingly returned 200.

Two TigerZZ posts link to historical Xun6 listings. These are third-party tools. Counts refer to what the page displayed at capture time.

| Blog release | Xun6 page capture | Listed size | Downloads |
| --- | --- | --- | --- |
| [December 17](https://tigerzz888.blogspot.com/2009/12/country-story-cscheat-12172009.html) | [CSCheat12172009.rar](https://web.archive.org/web/20091220052031/http://www.xun6.com:80/file/5fdf81018/CSCheat12172009.rar.html), Dec 20, 2009 | 70.38 KB | 1,042 |
| [December 24](https://tigerzz888.blogspot.com/2009/12/country-story-cscheat-12172009_24.html) | [CSCheat12242009.rar](https://web.archive.org/web/20091228091850/http://www.xun6.com:80/file/a2f599320/CSCheat12242009.rar.html), Dec 28, 2009 | 70.37 KB | 968 |

Only the HTML listings were verified. The blog HTML yielded neither SWF nor BIN filenames. No archive contents were verified.

Internet Archive metadata searches pairing RapidShare, 4shared, FileFactory, DepositFiles or Facebook with the title and known filenames returned no matches. This does not search inside every upload. CDX checks for SWF/BIN URLs below /game/farm/ on static.playfish.com, static-cdn.playfish.com and d2syub29v5lge2.cloudfront.net returned empty lists.

## Beijing QA

Public recommendations on [Liu Fangshuo’s profile](https://cn.linkedin.com/in/liu-fangshuo-b1239719) identify him as QA project manager for a team of over 20 people supporting multiple projects. Chang Gengxin describes reporting directly to Liu for more than four years. Maomao Li describes [Chang’s QA work at Playfish/EA](https://cn.linkedin.com/in/chang-gengxin-2b01b72b). [MobyGames](https://www.mobygames.com/company/15303/beijing-playfish-game-technology-ltd/) describes studio-wide QA responsibilities. No individual Country Story testing credit or possession of files has been established.
