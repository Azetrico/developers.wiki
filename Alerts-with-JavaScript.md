# alert() in JavaScript

### Browser compatibility:

Browser | Compatibility
------------ | -------------
Chrome | ✅
Momento | ✅
Firefox | ✅
Opera | ✅
Edge | ✅
Safari | ✅

✅= Fully Compatible

☑️ = Partially Compatible

❌ = Not Compatible


---

### To send alerts to a user on any browser, use the following JavaScript code:

`alert("Hello World!");`

This code is pretty self-explanatory, just put the what you want the alert to say in the `()`

---

### If you wish to only alert users of Azetrico's Momento browser, use the following JavaScript code:

`window.AppInventor.setWebViewString("Hello World!");`

Note that there are plans to change to change it in the future to `momento.message(“Hello World!”)`