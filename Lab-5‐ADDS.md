create a new ou in ADDS by opening ADDS and users, click new, click organizational unit
add the accounts, computers, groups ou in the new SYS255 ou
add users within the accounts ou
create a group within the groups ou and name it custom-desktop, adding only users alice and bob
go to group policy management under tools in the server manager
select the SYS255 ou within GPO
create new GPO in this domain, named sys255-desktop
click the newly created GPO and add group named custom-desktop
also add Domain Computers and remove Authenticated Users
click on Domain Computers and select allow on read and deny on apply group policy
go back and under user config under sys255-desktop and select desktop
select enable on remove Recycle Bin on desktop

