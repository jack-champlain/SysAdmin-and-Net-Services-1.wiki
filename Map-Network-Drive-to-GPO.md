1. Add new GPO to groups in SYS255
2. edit the GPO and select mapped drives
3. right click and select new
4. location will be the name of the share so \\fs01-jack\sales and drive letter was S
5. click common tab and select run in logged on users's security context, item level targeting
6. select new item and add the OU the group is in, so SYS255
7. right click and hit edit, go to user preferences, windows settings right click map drive and hit new
8. name correct share, so \\fs01-jack\sales and make sure to hit S drive
9. edit in common to select run in logged on users, item level targeting and select targeting and the OU for sys255
10 run gpupdate force on both computers