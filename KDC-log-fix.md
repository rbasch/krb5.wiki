When the KDC logs AS_REQ and TGS_REQ activity, it sometimes does not populate the server principal and substitutes <unknown server>. However, the server principal name is often available and was formerly logged properly in older distributions (1.10 and prior); AS_REQ logging issues only exist in 1.12 whereas TGS_REQ logging issues exist in both 1.11 and 1.12.

1. For AS_REQ, instead of parsing the client name, then searching for the client principal, then parsing the service name, and then looking up the service name, the sequence has been altered to first parse the client principal, then parse the service principal, and then proceed to finding the client and service principals in the database.

2. For TGS_REQ, instead of leaving the service name not populated for the logging until such time as the service name is found in the database, first set the service name to the entry in the TGS request. Upon successful lookup, the variable is set normally. Logging of the service principal in the TGS request can be useful for diagnostics and was standard behavior in older distributions.

On 30-Dec-2012, MIT committed a version of the patch into the 1.12.1 pullup target. However, it was potentially vulnerable to remote exploit whereby a NULL dereference might result if the TGS request is malformed. Below are the original versions of the patch, and the MIT version of the patch with a fix for the potential NULL dereference, and the final MIT commits which are being targeted for 1.12.1.

https://github.com/rbasch/krb5/commit/675c02025aa24ddc37c646d1501aae28372e8b7f (original patch; deprecated)

https://github.com/rbasch/krb5/commit/916d0ce976c26786efd85676fb7eb5adfe8f4cfc (MIT version)
https://github.com/rbasch/krb5/commit/2fe117814d468c6a642f59d8190f64386415b1c3 (fix for orig MIT patch)

MIT patches targeted for 1.12.1:<br>
https://github.com/krb5/krb5/commit/f37067776f9431879769f3874fdab6120ba3f155
https://github.com/krb5/krb5/commit/30589b2a1636de9f9b68591f0e546cb0fa21989f
