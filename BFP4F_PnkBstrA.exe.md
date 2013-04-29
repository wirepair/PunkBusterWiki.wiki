# Battlefield Play 4 Free PnkBstrA.exe
As of April 29th, 2013, BFP4F uses version 1036 of PnkBstrA. It is PunkBuster's initial loader service which, upon receiving a command will attempt to extract the latest version of PnkBstrB from the game process, install and start it. Upon receiving an unload command, it will stop and uninstall the PnkBstrB service.

## PnkBstrA.exe Service Installation and Start Up Procedure
As described in the Installation process section of this document, this service is first installed by the game wishing to use PunkBuster’s protection services. This service is merely a loader for the secondary PnkBstrB service. Once started, it enters into its service loop waiting for commands over a UDP socket from the game installer.

### PnkBstrA Service Details
Inside the Windows Service Procedure, a call is made to a function that attempts to verify and grant the service additional privileges. If any call fails to adjust the privilege (via the AdjustTokenPrivileges API call) the function returns, sets a flag and the service will enter into a sleep loop. PnkBstrA will grant itself the following privileges:

1. SeDebugPrivilege
2. SeLoadDriverPrivilege
3. SeSecurityPrivilege
4. SeProfileSingleProcessPrivilege
5. SeSystemEnvironmentPrivilege

After elevating itself, it will try to bind a UDP socket service on a hardcoded port value to the localhost interface. If the bind call fails, it will increment the port and try again (up to 100 times). Once bound, the service will call a number of registry related functions. It first creates a new key at "HKEY_LOCAL_MACHINE\SOFTWARE\Even Balance\PnkBstrA." Inside this key, two DWORD values are set; Port and Version. Port is set to either the hardcoded port value, or whichever port it was able to bind its service to. The second value is set to the PnkBstrA version.
![PnkBstrA registry values](images/pb_pnkbstra_registry.png)

At this point, privileges are acquired and initial setup is complete. The service then enters the Service ready state loop to begin accepting commands. 

## Communication Protocol
Commands are null terminated strings received over the bound UDP port. Each time a recvfrom() call is made, the function verifies that the sender came from localhost by calling inet_ntoa on the in_addr structure passed to the recvfrom call. While unnecessary, since the service is bound to the localhost interface only, it is a nice additional measure to ensure only packets from localhost are accepted. 

Commands first start with a single command character along with supporting parameters and values. Values are delimited by a single space character. Versions 1033-1036 of PnkBstrA support a total of four commands.

| Command  | Description  | Example Command/Response  |
| :------- |:-------------| :-----|
| l        | Load an executable and install it as a service | Input: lC :\windows\system32\PnkBstrB.exe <br>Output: l1 |
| u        | Unload PnkBstrB.exe (stops/uninstalls the service)|   Input: u<br>Output: l0 |
| v        | Return the version information back to client as a string. | Input: v<br>Output: v1036 |
| m        | Read N bytes of memory from supplied PID <br>starting from supplied base address. From the example input,<br>it will read 2048 bytes from base address 00400000 of process ID 4FC. | Input: m4FC 00400000 2048<br>Output: l0 |



### 'l' command
The 'l' command when passed a proper filename/path as its parameter will execute a series of steps. First, PnkBstrA will attempt to open and then delete the PnkBstrB service using the Windows OpenService, ControlService and DeleteService API calls. Next, without doing any validation on the supplied path, it calls fopen for reading binary file types. It should be noted that Windows network paths such as \\remotehost\some.exe are acceptable.

The file pointer from fopen() is checked prior to doing work if it is found to be invalid fclose() is still called on the invalid handle, triggering an exception and causing the service to crash. **By simply passing an invalid file any local user can crash PnkBstrA.exe in v1036.**

Even Balance clearly took some steps to restrict when and what types of files can be loaded via the ‘l’ command. The load process follows the below flow for version 1036:

1. Check if a load command has been processed with in the last five seconds. If it has, abort the load process.
2. Open file, get file contents and create an md5 hash of the entire file. 
3. If more than 3 load attempts have failed WinVerifyTrust checks, a message is logged and the load process exits.
4. WinVerifyTrust is called with the supplied file, meaning even if a file is self-signed, the certificate chain must trusted and exist in the system certificate store. It should be noted that adding to this store is not possible as a non-administrative user. If WinVerifyTrust fails, a load failed attempt count is incremented.
5. The file certificate’s Subject Name is matched against the string “Even Balance, Inc.” and time stamp values are checked by a call to the CertVerifyTimeValidity() function API.
6. The supplied file path then has its file contents copied to the %SYSTEMDIR%\PnkBstrB.exe file.
7. The file contents once again have their MD5 hash value calculated and compared against the initial hash that was created. If they do not match (i.e. someone attempted to switch the file in between verification and copying) the load fails and the process ends. This is an effective countermeasure against Time of Check Time of Use (TOCTOU) attacks.
8. CreateService and then StartService are called to create the PnkBstrB service with the new PnkBstrB.exe executable file.
9. An integer value proceeded by the l character is sent to the requesting client over UDP:
 1. 0 - Unsuccessful (WinVerifyTrust failed, certificate data invalid etcetera)
 2. 1 - The file has been successfully loaded as a service
 3. 2 – Load was already called within 5 seconds. 

### 'u' command
The ‘u’ command has no additional parameters or values and simply calls DeleteService on the PnkBstrB service. It is possible for any local user (or any process able to send UDP packets to a locally bound service) to stop and delete PnkBstrB.

### 'v' command
The ‘v’ command returns the PnkBstrA service version as a string, “v1033” for version 1033 and “v1036” for version 1036.

### 'm' command
The most interesting command is the ‘m’ command. The purpose of this command is to extract the PnkBstrB.exe executable from a running process, most likely from the game that is currently being installed or updated. Here the process differs greatly between versions 1033 and 1036. 

The value immediately following the m character up until the first whitespace character is treated as a Process ID (PID) in hex. The PID is passed to a call to OpenProcess with the attributes PROCESS_ALL_ACCESS. EnumProcessModules is called against the process handle and if it succeeds, GetModuleFileNameExA is called for every module loaded in that remote process. The filename returned from GetModuleFileNameExA is checked to ensure: 

1. Module name ends in “\pbcl.dll”
2. The module name is less than 10 characters
3. The SizeOfImage member after a call to GetModuleInformation is greater than 500000 and less than 9000000 bytes.

The number of bytes specified in the SizeOfImage of the pbcl.dll module is allocated using malloc() and a call to ReadProcessMemory is called to extract the data from the previously opened process. A search for the string “PunkBuster Client (“ is made against this data to ensure that the data was extracted from a valid PunkBuster or game install process. If the string is NOT found, or the first call to EnumProcessModules failed, a flag is set. Provided extracting the pbcl.dll module's data succeeded and the search string was found, the data will be free()’d and the rest of the command buffer is processed.

The next parameter from the m command is read as the base address and the final parameter is read as the number of bytes to be read from the process. All of these parameters are made into arguments for a secondary call to ReadProcessMemory. If the data is correctly read, the contents are then written to %SYSTEMDIR%\PnkBstrB.xtr and it calls the functions from the ‘l’ command to load and verify the newly written file.

While a rather risky approach to extracting the executable from a game installation, version 1033 was far worse in that it did not implement any of the protection features listed above. In fact it is possible to extract arbitrary data from memory from any process running on the local machine, including LSASS.exe. The only restriction is that a UDP packet be sent over the local interface and an attacker has the ability to read the contents of files of %SYSTEMDIR%, which all users can by default.

## Logging
Logs are output to C:\Windows\System32\LogFiles\PunkBustr\PnkBstrA.log.

### Example Logs
```
[01.30.2013 03:19:49] PnkBstrA v1036 Service Started Successfully. This service is a component of the PunkBuster Anti-Cheat system. Visit http://www.evenbalance.com for more information.
[01.30.2013 03:21:24] Attempting unload of pnkbstrb.
[01.30.2013 04:00:53] PnkBstrA v1036 Service Started Successfully. This service is a component of the PunkBuster Anti-Cheat system. Visit http://www.evenbalance.com for more information.
[02.02.2013 00:27:34] PnkBstrA v1036 Service Started Successfully. This service is a component of the PunkBuster Anti-Cheat system. Visit http://www.evenbalance.com for more information.
[02.02.2013 00:29:49] ERROR: Failed to delete existing PnkBstrB service
[02.02.2013 00:29:55] ERROR: Failed to delete existing PnkBstrB service
```
 