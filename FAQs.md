Some games load faster than cart speeds, and some games don't. Why is that?  
- Retail DSi: Some games like Game & Watch Collection 1&2, and Electroplankton, are 12MB or below, so as a result, the ROM is fully loaded into the 16MB RAM on first card read operation, then on the same and next card read, the data is loaded from the ROM loaded into RAM.
- Development DSi/3DS: Some games like Super Mario 64 DS, New Super Mario Bros, Advance Wars: Dual Strike, Bomberman, and the games mentioned above, are 28MB or below, so as a result, the ROM is fully loaded into the 32MB RAM on first card read operation, then on the same and next card read, the data is loaded from the ROM loaded into RAM.

Why do some games white screen or show the stock DSi/3DS error screen after one?  
- The game isn't compatible yet. If the game is listed as compatible on the version of nds-bootstrap that you're using, try formatting your SD card to FAT32 with 32kb cluster/allocation size.