# What the archives establish

## Client and data files

| Lead | Evidence | What remains unknown |
| --- | --- | --- |
| Game SWF | [A player reported opening a SWF in January 2010](https://web.archive.org/web/20100216091606/http://youon9.com/thread-29085-1-1.html) and seeing art for upcoming items. | No filename or URL was supplied. It could have been a separate graphics package. |
| country_story.swf | [Playfish's own HTML](https://web.archive.org/web/20100522063718/http://static.playfish.com/external/links/countrystory.html) embeds it as a 155 × 116 promotional widget. | Exclude this hit when identifying the playable client. |
| itemConfig.bin | [A May 2010 blog entry](https://free2sw4u.blogspot.com/2010/05/country-story-old-items-database.html) discusses a modified file. | Original bytes, version and full path remain unverified. |
| achievement.bin | The historical path reported in our research notes is `/game/farm/res_2.52.8/bin/achievement.bin`. | We have no verified copy. The path alone does not establish a host. |

## Launch and storage

The [archived Fupa embed](https://web.archive.org/web/20120701153223/http://www.fupa.com:80/embed.aspx?g=Country-Story) points to Facebook app **165747315075**. [KnightX's 2009 style](https://github.com/uso-archive/data/blob/877c3d0fa8cb6843c962a54b9f1d9bdffa1460fa/data/styles/21401.json) targets the Facebook canvas and Playfish's `/g/fb/farm` page. The dimensions in that stylesheet were a user preference.

[CSReturn2Req](https://github.com/jaredsohn/userscript/blob/46fcc9811c161584eedc87b49b08a2ee95fae6a0/scripts/7/79361.user.js) names the Facebook routes `gifts_accepted` and `end_send_regift`. [A Gamebase report](https://web.archive.org/web/20130517211109/http://cs.zone.gamebase.com.tw/zone/cs/forum/61169/topic/88546203/1) mentions Flash storage for d2syub29v5lge2.cloudfront.net. That domain served several games. A local settings folder cannot establish that the full game ran offline.

## Two achievements preserved in Playfish metadata

| Archived page | Condition | Points | Referenced image |
| --- | --- | ---: | --- |
| [Picked A Farmer](https://web.archive.org/web/20111103195911id_/http://farm.game.playfish.com:80/g/fb/farm/achievements/PickedAFarmer) | Choose a gender | 20 | NPC.png |
| [Socializer](https://web.archive.org/web/20111113185400id_/http://farm.game.playfish.com:80/g/fb/farm/achievements/Socializer) | Visit one friend | 20 | Heart.png |

These are HTML records. Neither confirms the contents of the binary achievements database.
