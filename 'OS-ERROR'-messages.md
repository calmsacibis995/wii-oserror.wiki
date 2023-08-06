Messages from `/title/00010002/48414141/content/00000006.app` on the Wii's NAND:
1. `OS ERROR: boot program not for RVL target. Please use correct boot program.`
2. `OS ERROR: apploader[D].img is not for RVL target. Please use correct apploader[D].img.`

The messages from `/title/00010002/48414141/content/00000008.app`, `/title/00010002/48414641/content/00000001.app`, `/title/00010002/48414641/content/00000003.app` are duplicates of the above.

Messages from `/title/00010002/48414241/content/00000060.app` on the Wii's NAND:
1. `OS ERROR: boot program not for RVL target. Please use correct boot program.`
2. `OS ERROR: apploader[D].img is not for RVL target. Please use correct apploader[D].img.`
3. `OS ERROR: This firmware is an improper version for this SDK. Please use a correct Firmware.`

Cause: It appears when a game requiring a certain version of IOS or higher is started on a different IOS. (e.g. A game that needs IOS55 is run on a console that has IOS30). It will result in Error #002 being displayed on the screen.