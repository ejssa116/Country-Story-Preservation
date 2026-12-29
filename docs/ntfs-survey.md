# Read-only NTFS metadata survey

The two public images were read by HTTP byte ranges without booting them. The NTFS master file table ($MFT) was located from the partition boot sector and its data runs. The following counts are bytes checked on each main Windows partition. SHA-1 identifiers come from Internet Archive metadata and were not independently recomputed.

| Image | Partition start (LBA) | MFT bytes scanned | Archive SHA-1 |
|---|---:|---:|---|
| [XP Media Center 2005 VDI](https://archive.org/details/windows-xp-media-center-edition-2005-vdi) | 63 | 16695296 | 4311b9a8b6d7746a47ad216268f1a552b24cd788 |
| [Windows 7 FaceBooK Edition VHD](https://archive.org/details/windows-7-face-boo-k-edition-2012_202409) | 206848 | 22806528 | 3b97dcb6d0ed375f27877ef0ef661e68a8c03510 |

## Findings

Case-insensitive UTF-16LE string searches in separately decoded blocks found no Playfish, Country Story, SharedObjects, .sol extension, numeric Farm_*.swf version or [seven priority BIN names](client-2.52.8.md). Both tables contained Content.IE5 and index.dat strings. Their presence does not establish gameplay.

File name attributes in SWF-positive blocks, excluding short aliases:

- XP — intro.swf, nav.swf, segment1.swf through segment5.swf.
- Windows 7 — audiblebar.swf, sb.swf, core.swf, head.swf, avthost.swf, desktopHub.swf, login.swf and avatar.swf.

None is tied to Country Story by the evidence inspected. This is a metadata screen. Names spanning block boundaries, opaque cache names, data in cache containers, compressed archives, unallocated sectors or other partitions could be missed. No browser history, credentials or user documents were collected.
