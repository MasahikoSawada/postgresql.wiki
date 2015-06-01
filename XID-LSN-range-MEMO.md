```:
NOTICE:  XIDs 92032 - 0, MultiXIDs 9 - 0, LSN 0/12734C58 (expires 0)
NOTICE:  XIDs 81792 - 92161, MultiXIDs 8 - 10, LSN 0/1010DC00 (expires 0)
NOTICE:  XIDs 71552 - 81921, MultiXIDs 7 - 9, LSN 0/F59B1B8 (expires 0)
NOTICE:  XIDs 61312 - 71681, MultiXIDs 6 - 8, LSN 0/CF6CA00 (expires 0)
NOTICE:  XIDs 51072 - 61441, MultiXIDs 5 - 7, LSN 0/C3D7990 (expires 0)
NOTICE:  XIDs 40832 - 51201, MultiXIDs 4 - 6, LSN 0/9EB5818 (expires 0)
NOTICE:  XIDs 30592 - 40961, MultiXIDs 3 - 5, LSN 0/8FCB138 (expires 0)
NOTICE:  XIDs 20352 - 30721, MultiXIDs 2 - 4, LSN 0/6B33C18 (expires 0)
NOTICE:  XIDs 10112 - 20481, MultiXIDs 1 - 3, LSN 0/420C888 (expires 0)
NOTICE:  XIDs 3 - 10241, MultiXIDs 1 - 2, LSN 0/0 (expires 0)
NOTICE:  page mature LSN 0/0

WARNING:  started new XID range, XIDs 10112-, MultiXIDs 1-, tentative LSN 0/40E1600
WARNING:  BEGIN :
	    rangeSwitchLSN = 0/40E1600,
	    rangeSwitchMinXid = 10112,
	    switchFinishXmin = 10003,
	    nextSwitchXid = 0
WARNING:  closed old XID range at 10241 (LSN 0/420C888)
WARNING:  CLOSE :
	    rangeSwitchLSN = 0/40E1600,
	    rangeSwitchMinXid = 10112,
	    switchFinishXmin = 0,
	    nextSwitchXid = 20241
	    xidlsnranges[0].minxid = 10112
	                   .maxxid = 0
	                   .beginlsn = 0/420C888

WARNING:  started new XID range, XIDs 20352-, MultiXIDs 2-, tentative LSN 0/6B04308
WARNING:  BEGIN :
	    rangeSwitchLSN = 0/6B04308,
	    rangeSwitchMinXid = 20352,
	    switchFinishXmin = 20241,
	    nextSwitchXid = 0
WARNING:  closed old XID range at 20481 (LSN 0/6B33C18)
WARNING:  CLOSE :
	    rangeSwitchLSN = 0/6B04308,
	    rangeSwitchMinXid = 20352,
	    switchFinishXmin = 0,
	    nextSwitchXid = 30481
	    xidlsnranges[0].minxid = 20352
	                   .maxxid = 0
	                   .beginlsn = 0/6B33C18
```