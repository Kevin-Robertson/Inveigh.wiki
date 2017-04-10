To cover as many use cases as possible, Inveigh has a lot of parameters (I’ll admit it’s an obnoxious amount at this point) for tweaking how Inveigh and Inveigh-Relay will run. This section contains a list of all current parameters with brief descriptions.  

# **Inveigh Parameters**

### Spoofing Related

* __LLMNR__ - Default = Enabled: (Y/N) Enable/Disable LLMNR spoofer.  
* __LLMNRTTL__ - Default = 30 Seconds: LLMNR TTL in seconds for the response packet.  
* __mDNS__ - Default = Disabled: (Y/N) Enable/Disable mDNS spoofing.  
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

### HTTP/HTTPS/Proxy Related

* __Challenge__ - Default = Random: 16 character hex NTLM challenge for use with the HTTP listener. If left blank, a random challenge will be generated for each request. This will only be used for non-relay captures.  
* __HTTP__ - Default = Enabled: (Y/N) Enable/Disable HTTP challenge/response capture.  
* __HTTPAuth__ - Default = NTLM: (Anonymous/Basic/NTLM/NTLMNoESS) HTTP/HTTPS server authentication type. This setting does not apply to wpad.dat requests. NTLMNoESS turns off the 'Extended Session Security' flag during negotiation.  
* __HTTPBasicRealm__ - Realm name for Basic authentication. This parameter applies to both HTTPAuth and WPADAuth.  
* __HTTPContentType__ - Default = text/html: Content type for HTTP/HTTPS responses. Does not apply to EXEs and wpad.dat. Set to "application/hta" for HTA files or when using HTA code with HTTPResponse. 
* __HTTPDefaultEXE__ - EXE filename within the HTTPDir to serve as the default HTTP/HTTPS response for EXE requests.  
* __HTTPDefaultFile__ - Filename within the HTTPDir to serve as the default HTTP/HTTPS response file. This file will not be used for wpad.dat requests.  
* __HTTPDir__ - Full directory path to enable hosting of basic content through the HTTP/HTTPS listener.   
* __HTTPIP__ - Default = Any: IP address for the HTTP listener.  
* __HTTPPort__ - Default = 80: TCP port for the HTTP listener.  
* __HTTPResetDelay__ - Default = Firefox: Comma separated list of keywords to use for filtering browser user agents. Matching browsers will have a delay before their connections are reset when Inveigh doesn't receive data. This can increase the chance of capturing authentication through a popup box with some browsers (Firefox).
* __HTTPResetDelayTimeout__ - Default = 30 Seconds: HTTPResetDelay timeout in seconds.
* __HTTPResponse__ - String or HTML to serve as the default HTTP/HTTPS response. This response will not be used for wpad.dat requests. This parameter will not be used if HTTPDir is set. Use PowerShell character escapes where necessary.  
* __HTTPS__ - Default = Disabled: (Y/N) Enable/Disable HTTPS challenge/response capture. Warning, a cert will be installed in the local store. If the script does not exit gracefully, manually remove the certificate. This feature requires local administrator access.  
* __HTTPSCertIssuer__ - Default = Inveigh: The issuer field for the cert that will be installed for HTTPS.  
* __HTTPSCertSubject__ - Default = localhost: The subject field for the cert that will be installed for HTTPS.   
* __HTTPSForceCertDelete__ - Default = Disabled: (Y/N) Force deletion of an existing certificate that matches HTTPSCertIssuer and HTTPSCertSubject.  
* __HTTPSPort__ - Default = 443: TCP port for the HTTPS listener.   
* __Proxy__ - Default = Disabled: (Y/N) Default = Disabled: (Y/N) Enable/Disable proxy server authentication captures.   
* __ProxyAuth__ - Default = NTLM: (Basic/NTLM/NTLMNoESS) Proxy server authentication type.  
* __ProxyIgnore__ - Default = Firefox: Comma separated list of keywords to use for filtering browser user agents. Matching browsers will not be sent the wpad.dat file used for capturing proxy authentications. Firefox does not work correctly with the proxy server failover setup. Firefox will be left unable to connect to any sites until the proxy is cleared. Remove "Firefox" from this list to attack Firefox. If attacking Firefox, consider setting -SpooferRepeat N to limit attacks against a single target so that victims can recover Firefox connectivity by closing and reopening.
* __ProxyIP__ - Default = Any: IP address for the proxy listener.   
* __ProxyPort__ - Default = 8492: TCP port for the proxy listener.  
* __WPADAuth__ - Default = NTLM: (Anonymous/Basic/NTLM/NTLMNoESS) HTTP/HTTPS server authentication type for wpad.dat requests. Setting to Anonymous can prevent browser login prompts. NTLMNoESS turns off the 'Extended Session Security' flag during negotiation.  
* __WPADAuthIgnore__ - Default = Disabled: Comma separated list of keywords to use for filtering browser user agents. Matching browsers will be skipped for NTLM authentication. This can be used to filter out browsers like Firefox that display login popups for authenticated wpad.dat requests such as Firefox.
* __WPADDirectFile__ - Default = Enabled: (Y/N) Enable/Disable serving a proxyless, all direct, wpad.dat file for wpad.dat requests. Enabling this setting can reduce the amount of redundant wpad.dat requests. This parameter is ignored when using WPADIP, WPADPort, or WPADResponse.  
* __WPADDirectHosts__ - Comma separated list of hosts to list as direct in the wpad.dat file. Listed hosts will not be routed through the defined proxy.  
* __WPADIP__ - Proxy server IP to be included in a basic wpad.dat response for WPAD enabled browsers. This parameter must be used with WPADPort.  
* __WPADPort__ - Proxy server port to be included in a basic wpad.dat response for WPAD enabled browsers. This parameter must be used with WPADIP.  
* __WPADResponse__ - wpad.dat file contents to serve as the wpad.dat response. This parameter will not be used if WPADIP and WPADPort are set. Use PowerShell character escapes where necessary.   

### Output Related

* __ConsoleOutput__ - Default = Disabled: (Low/Medium/Y/N) Enable/Disable real time console output. If using this option through a shell, test to ensure that it doesn't hang the shell. Medium and Low can be used to reduce output.  
* __ConsoleQueueLimit__ - Default = Unlimited: Maximum number of queued up console log entries when not using the real time console. 
* __ConsoleStatus__ - Default = Disabled: (Integer) Interval in minutes for displaying all unique captured hashes and credentials. This is useful for displaying full capture lists when running through a shell that does not have access to the support functions.  
* __ConsoleUnique__ - Default = Enabled: (Y/N) Enable/Disable displaying challenge/response hashes for only unique IP, domain/hostname, and username combinations when real time console output is enabled.    
* __FileOutput__ - Default = Disabled: (Y/N) Enable/Disable real time file output.  
* __FileOutputDirectory__ - Default = Working Directory: Valid path to an output directory for log and capture files. FileOutput must also be enabled. 
* __FileUnique__ - Default = Enabled: (Y/N) Enable/Disable outputting challenge/response hashes for only unique IP, domain/hostname, and username combinations when real time file output is enabled.  
* __LogOutput__ - Default = Enabled: (Y/N) Enable/Disable storing log messages in memory.   
* __OutputStreamOnly__ - Default = Disabled: (Y/N) Enable/Disable forcing all output to the standard output stream. This can be helpful if running Inveigh through a shell that does not return other output streams. Note that you will not see the various yellow warning messages if enabled.  
* __ShowHelp__ - Default = Enabled: (Y/N) Enable/Disable the help messages at startup.  
* __StatusOutput__ - Default = Enabled: (Y/N) Enable/Disable startup and shutdown messages.  

## Miscellaneous  

* __ElevatedPrivilege__ - Default = Auto: (Auto/Y/N) Set the privilege mode. Auto will determine if Inveigh is running with elevated privilege. If so, options that require elevated privilege can be used.
* __Inspect__ - (Switch) Disable LLMNR, NBNS, HTTP, HTTPS, and SMB in order to only inspect LLMNR/NBNS traffic. 
* __IP__ - Local IP address for listening and packet sniffing. This IP address will also be used for LLMNR/mDNS/NBNS spoofing if the SpooferIP parameter is not set.  
* __MachineAccounts__ - Default = Disabled: (Y/N) Enable/Disable showing NTLM challenge/response captures from machine accounts.   
* __SMB__ - Default = Enabled: (Y/N) Enable/Disable SMB challenge/response capture. Warning, LLMNR/NBNS spoofing can still direct targets to the host system's SMB server. Block TCP ports 445/139 or kill the SMB services if you need to prevent login requests from being processed by the Inveigh host.  
* __StartupChecks__ - Default = Enabled: (Y/N) Enable/Disable checks for in use ports and running services on startup.  
* __RunCount__ - Default = Unlimited: (Integer) Number of NTLMv1/NTLMv2 captures to perform before auto-exiting.  
* __RunTime__ - Default = Unlimited: (Integer) Run time duration in minutes.   
* __Tool__ - Default = 0: (0/1/2) Enable/Disable features for better operation through external tools such as Metasploit's Interactive Powershell Sessions and Empire. 0 = None, 1 = Metasploit, 2 = Empire

# **Inveigh-Relay Parameters**

### Relay Related

* __Command__ - Command to execute on SMB relay target. Use PowerShell character escapes where necessary. 
* __RelayAutoDisable__ - Default = Enable: (Y/N) Automaticaly disable SMB relay after a successful command execution on target.  
* __RelayAutoExit__ - Default = Default = Enable: (Y/N) Enable/Disable automaticaly exiting after a relay is disabled due to success or error.  
* __SMB1__ - (Switch) Force SMB1. The default behavior is to perform SMB version negotiation and use SMB2 if supported by the target.   
* __Service__ - Default = 20 Character Random: Name of the service to create and delete on the target.   
* __Target__ - IP address of system to target for SMB relay.  
* __Usernames__ - Default = All Usernames: Comma separated list of usernames to use for relay attacks. Accepts both username and domain\username format.  

### HTTP/HTTPS/Proxy Related
 
* __Challenge__ - Default = Random: 16 character hex NTLM challenge for use with the HTTP listener. If left blank, a random challenge will be generated for each request. Note that during SMB relay attempts, the challenge will be pulled from the SMB relay target. 
* __HTTP__ - Default = Enabled: (Y/N) Enable/Disable HTTP challenge/response capture.  
* __HTTPIP__ - Default = Any: IP address for the HTTP/HTTPS listener.  
* __HTTPPort__ - Default = 80: TCP port for the HTTP listener.  
* __HTTPResetDelay__ - Default = Firefox: Comma separated list of keywords to use for filtering browser user agents. Matching browsers will have a delay before their connections are reset when Inveigh doesn't receive data. This can increase the chance of capturing/relaying authentication through a popup box with some browsers (Firefox).
* __HTTPResetDelayTimeout__ - Default = 30 Seconds: HTTPResetDelay timeout in seconds.
* __HTTPS__ - Default = Disabled: (Y/N) Enable/Disable HTTPS challenge/response capture. Warning, a cert will be installed in the local store and attached to port 443. If the script does not exit gracefully, execute "netsh http delete sslcert ipport=0.0.0.0:443" and manually remove the certificate from "Local Computer\Personal" in the cert store.  
* __HTTPSCertIssuer__ - Default = Inveigh: The issuer field for the cert that will be installed for HTTPS.  
* __HTTPSCertSubject__ - Default = localhost: The subject field for the cert that will be installed for HTTPS.   
* __HTTPSForceCertDelete__ - Default = Disabled: (Y/N) Force deletion of an existing certificate that matches HTTPSCertIssuer and HTTPSCertSubject.      
* __Proxy__ - Default = Disabled: (Y/N) Default = Disabled: (Y/N) Enable/Disable proxy server authentication captures.  
* __ProxyIgnore__ - Default = Firefox: Comma separated list of keywords to use for filtering browser user agents. Matching browsers will not be sent the wpad.dat file used for capturing proxy authentications. Firefox does not work correctly with the proxy server failover setup. Firefox will be left unable to connect to any sites until the proxy is cleared. Remove "Firefox" from this list to attack Firefox. If attacking Firefox, consider setting -SpooferRepeat N to limit attacks against a single target so that victims can recover Firefox connectivity by closing and reopening.  
* __ProxyIP__ - Default = Any: IP address for the proxy listener.   
* __ProxyPort__ - Default = 8492: TCP port for the proxy listener.  
* __WPADAuth__ - Default = NTLM: (Anonymous/NTLM) HTTP/HTTPS server authentication type for wpad.dat requests. Setting to Anonymous can prevent browser login prompts.
* __WPADAuthIgnore__ - Default = Disabled: Comma separated list of keywords to use for filtering browser user agents. Matching browsers will be skipped for NTLM authentication. This can be used to filter out browsers like Firefox that display login popups for authenticated wpad.dat requests such as Firefox.

### Output Related

* __ConsoleOutput__ - Default = Disabled: (Low,Medium,Y,N) Enable/Disable real time console output. If using this option through a shell, test to ensure that it doesn't hang the shell. Medium and Low can be used to reduce output.   
* __ConsoleQueueLimit__ - Default = Unlimited: Maximum number of queued up console log entries when not using the real time console. 
* __ConsoleStatus__ - Default = Disabled: (Integer) Interval in minutes for displaying all unique captured hashes and credentials. This is useful for displaying full capture lists when running through a shell that does not have access to the support functions.  
* __ConsoleUnique__ - Default = Enabled: (Y/N) Enable/Disable displaying challenge/response hashes for only unique IP, domain/hostname, and username combinations when real time console output is enabled.   
* __FileOutput__ - Default = Disabled: (Y/N) Enable/Disable real time file output.  
* __FileOutputDirectory__ - Default = Working Directory: Valid path to an output directory for log and capture files. FileOutput must also be enabled. 
* __LogOutput__ - Default = Enabled: (Y/N) Enable/Disable storing log messages in memory.   
* __OutputStreamOnly__ - Default = Disabled: Enable/Disable forcing all output to the standard output stream. This can be helpful if running Inveigh Relay through a shell that does not return other output streams. Note that you will not see the various yellow warning messages if enabled.  
* __ShowHelp__ - Default = Enabled: (Y/N) Enable/Disable the help messages at startup.  
* __StatusOutput__ - Default = Enabled: (Y/N) Enable/Disable startup and shutdown messages.  

## Miscellaneous  

* __MachineAccounts__ - Default = Disabled: (Y/N) Enable/Disable showing NTLM challenge/response captures from machine accounts. 
* __RunTime__ - Default = Unlimited: (Integer) Run time duration in minutes.  
* __Tool__ - Default = 0: (0,1,2) Enable/Disable features for better operation through external tools such as Metasploit's Interactive Powershell Sessions and Empire. 0 = None, 1 = Metasploit, 2 = Empire
