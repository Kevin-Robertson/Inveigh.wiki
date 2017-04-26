Unneeded code can be removed from the module to reduce the function sizes.

# **Inveigh.ps1**

* __Comments__ – Everything in the initial comment block can be removed.
* __$HTTP_scriptblock__ – The scriptblock can be removed if HTTP/HTTPS/Proxy captures are not needed.
* __$sniffer_scriptblock__ – The scriptblock can be removed if privileged spoofing and SMB captures are not needed.
* __$LLMNR_spoofer_scriptblock__ – The scriptblock can be removed if the unprivileged LLMNR spoofer is not needed.
* __$mDNS_spoofer_scriptblock__ - The scriptblock can be removed if the unprivileged mDNS spoofer is not needed.
* __$NBNS_spoofer_scriptblock__ - The scriptblock can be removed if the unprivileged NBNS spoofer is not needed.
* __$NBNS_bruteforce_spoofer_scriptblock__ - The scriptblock can be removed if the NBNS bruteforce spoofer is not needed.
* __Support Functions__ - Any of the support functions can be removed if not needed.

# **Inveigh-Relay.ps1**

* __Comments__ – Everything in the initial comment block can be removed.
* __SMB1 Packet Functions__ – If SMB1 is not needed, all packet functions from Get-PacketSMBSessionSetupAndXRequest to Get-PacketSMBLogoffAndXRequest can be removed.
* __SMB1 Code__ – If SMB1 is not needed, all code within the `if($SMB_version -eq 'SMB1')` if statement can be removed.
* __SMB2 Packet Functions__ – If SMB2 is not needed, all packet functions from Get-PacketSMB2Header to Get-PacketSMB2SessionLogoffRequest can be removed.
* __SMB2 Code__ – If SMB2 is not needed, all code within the `if($SMB_version -eq 'SMB1')` else statement can be removed.
* __Support Functions__ - Any of the support functions can be removed if not needed.