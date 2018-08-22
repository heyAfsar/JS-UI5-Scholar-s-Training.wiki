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
# eclipse example 2

**creating simple calculator**
### App.view.xml
```
<core:View xmlns:core="sap.ui.core" xmlns:mvc="sap.ui.core.mvc" xmlns="sap.m" xmlns:f="sap.ui.layout.form"
		controllerName="calculator.App" xmlns:html="http://www.w3.org/1999/xhtml">
	<Page title="Title">
		<content>
			<VBox>
				<f:SimpleForm 
				id="SimpleFormChange354" 
				editable="true">
				
					<Label text="First Number"/>
					<Input type="Number" id="num1"/>
					<Label text="Second Number"/>
					<Input type="Number" id="num2"/>
					<Toolbar>
						<ToolbarSpacer/>
						<Button text="Add" press="onPressAdd"/>
						<Button text="Sub" press="onPressSub"/>
						<Button text="Mul" press="onPressMul"/>
						<Button text="Div" press="onPressDiv"/>
					</Toolbar>
				</f:SimpleForm>
			</VBox>
		</content>
	</Page>
</core:View>
````
### App.controller.js
```
sap.ui.define([
	"sap/ui/core/mvc/Controller",
	"sap/m/MessageToast"
], function (Controller, MessageToast) {
	"use strict";

	return Controller.extend("opensap.myapp.controller.App", {

		onPressAdd : function () {
			// read msg from i18n model
			var num1 = parseInt(this.getView().byId("num1").getValue());
			var num2 = parseInt(this.getView().byId("num2").getValue());
			// show message
			MessageToast.show(num1+num2);
		},
	
		onPressSub: function() {
			var num1 = parseInt(this.getView().byId("num1").getValue());
			var num2 = parseInt(this.getView().byId("num2").getValue());
			// show message
			MessageToast.show(num1-num2);
		},
		
		onPressMul: function() {
			var num1 = parseInt(this.getView().byId("num1").getValue());
			var num2 = parseInt(this.getView().byId("num2").getValue());
			// show message
			MessageToast.show(num1*num2);
		},
		
		onPressDiv: function() {
			var num1 = parseInt(this.getView().byId("num1").getValue());
			var num2 = parseInt(this.getView().byId("num2").getValue());
			// show message
			MessageToast.show(num1/num2);
		}
	});
});
````


```
sap.ui.define([ "sap/ui/core/mvc/Controller", "sap/m/MessageToast" ], 
		function( Controller, MessageToast) {
	"use strict";

	return Controller.extend("ui5training.View1", {
		
		handleClick : function(oEvent) {
			var sum = parseInt(this.getView().byId("first").getValue()) + parseInt(this.getView().byId("second").getValue());
			MessageToast.show("the sum is:" + sum);
		},
		handleClick2 : function(oEvent){
			alert("I was also clicked!");
		}
		
	});
});
````
