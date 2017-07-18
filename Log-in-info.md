# 1. Navagator Server Remote Desktop

IP: 10.155.137.100
Username: HQuser
Password: Help123$

# 2. FTP Server Info

SUSE Server
IP Address: 10.155.136.96
Username: tsdn
Password: Changeme_123

Put any file under /opt/tsdn_opt, then you can use ftp command in Navagator MML to copy it to OSN902:

     copy-rfile:0,rfr,"ftp://tsdn:Changeme_123@10.155.136.96:21/test.txt","file://ofs2/linux/test.txt",allow


# 3. OSN902 Device Info

IP Address: 10.155.136.94/95
Username: 

# 4. IP Route Add
