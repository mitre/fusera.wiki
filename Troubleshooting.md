If you cannot successfully run fusera, first check that you have access to the SRA Nameservice API by invoking:
```
curl -X POST "https://www.ncbi.nlm.nih.gov/Traces/names/names.fcgi?acc=SRR1601276&version=xc-1.0&location=s3.us-east-1"
```
If this command has issues, contact your network administrator to resolve network/proxy issues.