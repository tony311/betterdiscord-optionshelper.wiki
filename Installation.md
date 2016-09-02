1. Copy the code block from [code.js](code.js) into your plugin's file.
2. Change `PLUGIN_CONSTRUCTOR_HERE` to your plugin's constructor (for example, `myPlugin`)
3. In your `start` method, create a reference to the helper:

	```js
	var OptionsPlugin = this.getOptionsPlugin();
	```

4. Right under that, call the constructor and assign it to a variable:

	```js
	this.options = new OptionsPlugin({
		plugin:      this,
		storageKey:  "options-test",
		defaults:    {
			text:   {value:"Text", type:"text",   label:"Some text", help:"This is some help text under the label"},
			number: {value:50,     type:"number", label:"A number", help:"This is some help text under the label"},
			range:  {value:50,     type:"range",  label:"A range", min:40, max:50, percent:false, help:"This is some help text under the label" },
			toggle: {value:true,   type:"toggle", label:"A toggle", help:"This is some help text under the label"},
			select: {value:"One",  type:"select", label:"A dropdown", help:"This is some help text under the label", options:["One", "Two", "Three"]},
		},

		onSave:function(key,value){
			console.log(key + " was set to " + value);
		},
		onReset:function(){
			console.log("Settings were reset");
		}
	});
	```

5. Load values from localStorage:

	```js
	this.options.load();
	```

6. Set up the settings window:

	```js
	myPlugin.prototype.getSettingsPanel = function() {
		// BD bug: getSettingsPanel() is called even if plugin isn't enabled
		// in which case this.options doesn't exist, so check first
		if (this.options) return this.options.settingsHTML();
	}
	```

7. Use!:

	```js
	this.options.get("someoption");
	this.options.set("someoption", "new value");
	```