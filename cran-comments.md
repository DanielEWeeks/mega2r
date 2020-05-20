## Test environments
* Ubuntu 16.04.1, R Under development (unstable) (2020-05-19 r78490) 
* OS X 10.13.6, R version 4.0.0 (2020-04-24)

## R CMD check results
On OS X, there were no ERRORs or WARNINGs.
But one NOTE:
"Days since last update: 4"


On Ubuntu, the status is reported as "1 NOTE" about a
possibly invalid URL.

The URL warning is a function of us using a CertBot-supplied 
security certificate that is apparently not acceptable to our
Ubuntu test machine.  However, no such URL warning is generated 
when tested from the OS X system.


## Excerpts from the 00check.log generated on the Ubuntu system:

* using log directory ‘/home/dweeks/test/Mega2R.Rcheck’
* using R Under development (unstable) (2020-05-19 r78490)
* using platform: x86_64-pc-linux-gnu (64-bit)
* using session charset: UTF-8
* using option ‘--as-cran’
* checking for file ‘Mega2R/DESCRIPTION’ ... OK
* this is package ‘Mega2R’ version ‘1.0.7’
* checking CRAN incoming feasibility ... NOTE
Maintainer: ‘Daniel E. Weeks <weeks@pitt.edu>’

Days since last update: 4

Found the following (possibly) invalid URLs:
  URL: https://watson.hgen.pitt.edu/mega2/mega2r/
    From: DESCRIPTION
    Status: Error
    Message: libcurl error code 60:
      	SSL certificate problem: unable to get local issuer certificate
      	(Status without verification: OK)
  URL: https://watson.hgen.pitt.edu/register/
    From: DESCRIPTION
    Status: Error
    Message: libcurl error code 60:
      	SSL certificate problem: unable to get local issuer certificate
      	(Status without verification: OK)
* checking package namespace information ... OK
* checking package dependencies ... OK

...

* checking for non-standard things in the check directory ... OK
* checking for detritus in the temp directory ... OK
* DONE
Status: 1 NOTE

