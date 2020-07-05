# Moonlight Configuration

# Moontlight Common Problems
## Nvidia Driver
Using Moonlight may crash the system and corrupt the graphics drivers so that when Windows start you get a blue screen
### Solution 1: Reinstalling the Non-Nvidia Graphics Driver
- Start Windows in Safe Mode
- Press Windows Key + R then type devmgm.msc (or right click "This PC"->Manage)
- Go to Display adaptors
- Right click on the Non-Nvidia Driver (for example Intel(R) HD Graphics 4600)
- Uninstall device
- Restart Windows

### Solution 2: Reinstalling the Nvidia Graphics Driver
- If solution 1 failed use this tool: https://www.guru3d.com/files-details/display-driver-uninstaller-download.html
- Afterwards install all Nvidia programs and drivers again