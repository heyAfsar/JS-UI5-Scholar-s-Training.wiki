## Get code from here
```
https://flpnwc-sapitcloud.dispatcher.us1.hana.ondemand.com/sites?siteId=4275776b-73c5-4e52-922b-94d4cda46b3e#Shell-home
````
> sap.ui.getCore();

>  this.getView();

```
sap.ui.define([ "sap/ui/core/mvc/Controller", "sap/m/MessageToast" ], 
		function( Controller, MessageToast) {
	"use strict";

	return Controller.extend("ui5training1.View1", {
		showToast : function(oEvent) {
			MessageToast.show("the button was clicked!");
		}
	});
});
````

