## Ops wikis to read
1. https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=WCMSOps&title=LANA+-+Log+Always+Never+Assume#LANALogAlwaysNeverAssume-lanasplunk 
2. https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=WCMSOps&title=Lana+Processes
3. https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=WCMSOps&title=Splunk#Splunk-AccesstoSplunkindexesa.k.a.INEEDACCESS

## How to use Lana
This will log a message: `window.lana.log(message, { s: 10, tags: 'block' });`.
Our Lana integration is borrowed from the [Milo one](https://github.com/adobecom/milo/blob/main/libs/utils/lana.md). Check it out!

Default sampling rate is 1%. We plan to give Unhandled Block errors a sampling rate of 10%.

Attaching tags can help categorize group messages. Currently used ones are:
* `block` for unhandled errors thrown in a block
* `templates-api` for when templates api not returning results given the props
* `module` for importing errors like js/css files

#### Environments
* Logs sent from *.adobe.com or *.corp.adobe.com or *.stage.adobe.com will be sent to the prod endpoint, and stored in prod index
* Other logs (from .page .live) will be sent to the stage endpoint, and stored in the stage index
* Logs sent from localhost will not be sent unless with debug flag (on a page with `?lanadebug`). But they will be logged out in the browser console anyway.

Once with access, you should see unfiltered nonprod-logs in the last 5 mins using this [Splunk query](https://splunk-us.corp.adobe.com/en-US/app/app_log_always_never_assume/search?earliest=-5m&latest=now&q=search%20index%3Dlana_nonprod%20l_client%3Dexpress&display.page.search.mode=smart&dispatch.sample_ratio=1&sid=1693424800.18660_0FA13A7A-1AD0-4A70-A3E1-03464296278D)

#### Splunk Reports and Dashboards
INCOMING

#### Alerts and CSO
INCOMING