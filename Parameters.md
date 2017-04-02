# **Inveigh Parameters**

### Spoofing Related

* __Challenge__ - Default = Random: 16 character hex NTLM challenge for use with the HTTP listener. If left blank, a random challenge will be generated for each request. This will only be used for non-relay captures.  
* __LLMNR__ - Default = Enabled: (Y/N) Enable/Disable LLMNR spoofer.  
* __LLMNRTTL__ - Default = 30 Seconds: LLMNR TTL in seconds for the response packet.  
* __mDNS__ - Default = Disabled: (Y/N) Enable/Disable mDNS QU spoofing.  
* __mDNSTTL__ - Default = 120 Seconds: mDNS TTL in seconds for the response packet.  
* __mDNSTypes__ - Default = QU: (QU,QM) Comma separated list of mDNS types to spoof. Note that QM will send the response to 224.0.0.251.
* __NBNS__ - Default = Disabled: (Y/N) Enable/Disable NBNS spoofer.  
* __NBNSTTL__ - Default = 165 Seconds: NBNS TTL in seconds for the response packet.  
* __NBNSTypes__ - Default = 00,20: Comma separated list of NBNS types to spoof. Types include 00 = Workstation Service, 03 = Messenger Service, 20 = Server Service, 1B = Domain Name  
* __NBNSBruteForce__ - Default = Disabled: (Y/N) Enable/Disable NBNS brute force spoofer.  
* __NBNSBruteForceHost__ - Default = WPAD: Hostname for NBNS brute force spoofer.  
* __NBNSBruteForcePause__ Default = Disabled: (Integer) Time in seconds the NBNS brute force spoofer will stop spoofing after an incoming HTTP request is received.  
* __SpooferHostsIgnore__ - Default = All: Comma separated list of requested hostnames to ignore when spoofing.  
* __SpooferHostsReply__ - Default = All: Comma separated list of requested hostnames to respond to when spoofing with LLMNR and NBNS. Listed hostnames will override the whitelist created through SpooferLearning.  
* __SpooferIP__ - Response IP address for spoofing. This parameter is only necessary when redirecting victims to a system other than the Inveigh host.  
* __SpooferIPsIgnore__ - Default = All: Comma separated list of source IP addresses to ignore when spoofing.  
* __SpooferIPsReply__ - Default = All: Comma separated list of source IP addresses to respond to when spoofing.  
* __SpooferLearning__ - Default = Disabled: (Y/N) Enable/Disable LLMNR/NBNS valid host learning. If enabled, Inveigh will send out LLMNR/NBNS requests for any received LLMNR/NBNS requests. If a response is received, Inveigh will add the hostname to a spoofing blacklist. The valid system must respond to the protocol type that matches the protocol of the original request in order to be blacklisted.  
* __SpooferLearningDelay__ - (Interger) Time in minutes that Inveigh will delay spoofing while valid hosts are being blacklisted through SpooferLearning.  
* __SpooferLearningInterval__ - Default = 30 Minutes: (Interger) Time in minutes that Inveigh will wait before sending out an LLMNR/NBNS request for a hostname that has already been checked through SpooferLearning.  
* __SpooferRepeat__ - Default = Enabled: (Y/N) Enable/Disable repeated LLMNR/NBNS spoofs to a victim system after one user challenge/response has been captured.  
