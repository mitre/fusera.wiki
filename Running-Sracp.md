Access the help with `sracp -h`:

```
NAME:
   sracp - 

USAGE:
   sracp [global options] mountpoint
   
VERSION:
   0.0.-beta
   
GLOBAL OPTIONS:
   --ngc value                       path to an ngc file that contains authentication info. [$DBGAP_CREDENTIALS]
   --acc value                       comma separated list of SRR#s that are to be mounted. [$DBGAP_ACC]
   --only value, --file-types value  comma separated list of file types to copy. [$DBGAP_ONLY]
   --acc-file value                  path to file with comma or space separated list of SRR#s that are to be mounted. [$DBGAP_ACCFILE]
   --loc value                       preferred region. [$DBGAP_LOC]
   --endpoint value                  Change the endpoint sracp uses to communicate with NIH API. Only to be used for advanced purposes. [$DBGAP_ENDPOINT]
   
MISC OPTIONS:
   --help, -h     Print this help text and exit successfully.
   --debug        Enable debugging output. [$SRACP_DEBUG]
   --version, -v  print the version
   ```