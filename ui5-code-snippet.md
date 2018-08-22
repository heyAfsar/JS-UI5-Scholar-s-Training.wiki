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
## full fledge Page
> update view.xml
```
<mvc:View controllerName="com.sap.UI5Training.controller.View1" xmlns:mvc="sap.ui.core.mvc" displayBlock="true" xmlns="sap.m">
	<!--//App has "backgroundColor" property and "pages" aggregation-->
	<App id="idAppControl" backgroundColor="#ffeeff">
		<!--// pages has "Page" Aggregation , notice the lowercase of pages and upperCase of Page.-->
		<pages>
			<!--//Page has properties like title, showNavButton,etc and aggregations like headerContent, content , footer-->
			<Page title="{i18n>page0}" id="page1">
				<headerContent>
					<Button icon="sap-icon://action" tooltip="Share"/>
					<!--// showing use of icon , explore sap icon explorer-->
				</headerContent>
				<content>
					<!--// using tile with header, subheader property and "press" Event and handling it with a userDefined method., check that method in controller-->
					<GenericTile header="Click on me" subheader="To visit next page" press="NavToNextPage"></GenericTile>
					<!-- use class and add some sap defined css for margin here-->
				</content>
				<footer>
					<Toolbar>
						<ToolbarSpacer/>
						<Button text="Go to next view" type="Accept" press="routeToNextView"/>
					</Toolbar>
				</footer>
			</Page>
			<Page title="{i18n>page2}" id="page2" showNavButton="true" navButtonTap="moveBack">
				<content></content>
			</Page>
		</pages>
	</App>
</mvc:View>
````

> update controller.js

```
sap.ui.define([
	"sap/ui/core/mvc/Controller"
], function (Controller) {
	"use strict";
	//1st argument is controller's full path and name
	return Controller.extend("com.sap.UI5Training.controller.View1", {
		//function to navigate from one page to another in an app. using "to" method. Syntax: app.to(page);
		NavToNextPage: function (oEvent) {
			this.getView().byId("idAppControl").to(this.getView().byId("page2"));
		},
		//function to navigate from current page to previous page in the app. using "back" method. Syntax: app.back();
		moveBack: function () {
			this.getView().byId("idAppControl").back();
		},
		
		//function to route from one view to another
		routeToNextView: function (oEvent) {
			var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
			oRouter.navTo("view2");
		}
	});
});
````