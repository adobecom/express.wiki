# Lana Integration
## Ops wikis to read
1. https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=WCMSOps&title=LANA+-+Log+Always+Never+Assume#LANALogAlwaysNeverAssume-lanasplunk 
2. https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=WCMSOps&title=Lana+Processes
3. https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=WCMSOps&title=Splunk#Splunk-AccesstoSplunkindexesa.k.a.INEEDACCESS

## How to use Lana
This will log a message: `window.lana.log(message, { s: 10, tags: 'block' });`. 

Default sampling rate is 1%.

Exceptions:
1. Unhandled Block errors now have a sampling rate of 10%.

Attaching tags can help categorize group messages. Currently used ones are:
* `block` for unhandled errors thrown in a block
* `templates-api` for when templates api not returning results given the props
* `module` for importing errors like js/css files