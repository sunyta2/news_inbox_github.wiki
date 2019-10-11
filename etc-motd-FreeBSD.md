# /etc/motd Freebsd<br/>
수집한다.유용한 명령을 Freebsd




- pkg install en-freebsd-doc # For other languages,, replace "en" with a language code like de or fr.


- If you need to create a FAT32 formatted USB thumb drive, find out its devicename running dmesg(8) after inserting it. Then create an MBR schema, a single slice and format it:
- gpart create -s MBR ${devicename}
- gpart add -t fat32 ${devicename}
- newfs_msdos -F 32 -L thumbdrive ${devicename}s1


- look, yes


- korean_fonts
- cd /usr/ports/korean/nanumcoding-ttf/ && make install clean # FreshPorts -- Search: https://www.freshports.org/search.php?query=nanum&search=go&num=10&stype=name&method=match&deleted=excludedeleted&start=1&casesensitivity=caseinsensitive


