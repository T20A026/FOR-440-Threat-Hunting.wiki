## SO Configuration




## Sysmon install:

Download and extract the sysinternals suite [here](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite)

Extract the folder, and look for "Sysmon64.exe". Separate this from the rest into a tools folder

Next grab a confiig filre for sysmon [here](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwj5ufCd2qCBAxXSEFkFHdZTD_cQFnoECBYQAQ&url=https%3A%2F%2Fgithub.com%2FSwiftOnSecurity%2Fsysmon-config&usg=AOvVaw2qpXhCsT1-4tm3DK1qm6Tl&opi=89978449). This Config is made by SwiftOnSecurity.

Now extract that file, and place it in the tools directory for use.

Install sysmon using ```Sysmon64.exe -i -h sha1,md5,imphash -accepteula``` this command installes with the hashes we need, and auto accepts the EULA

Then configure Sysmon with ``` sysmon65.exe -c sysmonconfig-ecport.xml``` to preload the config from SwiftOnSecurity