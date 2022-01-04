## Azure / Office 365 Credentials

Use `/u:.\\AzureAD\\user@org.com` or `/u:'.\\AzureAD\user@org.com'` (captioned by the '')

See https://github.com/FreeRDP/FreeRDP/issues/5972

## FreeRDP shipped with my distribution is rather old - is there a recent version?
The FreeRDP team provides nightly builds for some distributions have a look to [Pre-Builds](/FreeRDP/FreeRDP/wiki/PreBuilds).

For ubuntu it is also possible to use [remmina](https://remmina.org/) which is shipping their own build of freerdp

For other distributions are currently no daily packages available so you will need to build from source - see [compilation](/FreeRDP/FreeRDP/wiki/Compilation). 

## I am experiencing severe audio lag when viewing multimedia content.
Further reading:
* http://comments.gmane.org/gmane.network.freerdp.devel/1469
* https://github.com/FreeRDP/FreeRDP/issues/352

### For v1.0.x
Use the ``--data latency:X --`` argument to specify the audio latency.  X is in milliseconds.

Example command line:

``xfreerdp -u user --no-nla -f --plugin rdpsnd --data latency:50 -- 192.168.x.x``

## Windows client does not provide any output
Windows does not allow terminal output from an application. Try ``wfreerdp.exe >log.txt 2>&1`` to redirect the output to a file.