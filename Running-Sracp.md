Access the help with `sracp -h`:

```
NAME:
   sracp - 

USAGE:
   sracp [global options] mountpoint
   
VERSION:
   0.0.-beta
   
GLOBAL OPTIONS:
   --ngc value       path to an ngc file that contains authentication info. [$DBGAP_CREDENTIALS, $SRACP_NGCFILE, $SRACP_CREDENTIALS]
   --acc value       comma separated list of SRR#s that are to be copied. [$DBGAP_ACC, $SRACP_ACC]
   --acc-file value  path to file with comma or space separated list of SRR#s that are to be copied. [$DBGAP_ACCFILE, $SRACP_ACCFILE]
   --loc value       preferred region. [$DBGAP_LOC, $SRACP_LOC]
   
MISC OPTIONS:
   --help, -h     Print this help text and exit successfully.
   --debug        Enable debugging output.
   --version, -v  print the version
   ```