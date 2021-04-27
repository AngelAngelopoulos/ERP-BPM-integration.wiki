# Form Script
ERP allows the use of scripts, these scripts let add client side logic to the forms through javaScript.

_*Note: this scripts also can be added in the server side using Python._}

A {doctype}.js is always created when a new Doctype is created, this is where we can write the new form script

### Syntax:

```
frappe.ui.form.on(doctype, {
    event1() {
        // handle event 1
    },
    event2() {
        // handle event 2
    }
})

```

After the use of the "form" it is neccessary to use a Form Event, this events triggers the Form Scripts.
The Events use _**frm**_ as the first parameter in their handler functions.

## Client Scripts

Client Scripts are Custom Form Scripts that were written for a specific logic used in a site.

### Create a Client Script

To create a new Client Script to be used it´s neccessary to access the frappe framework, right in there the following steps are:

**Home > Customization > Client Script > Click the "New" option**

![Client Script creation example](https://frappeframework.com/docs/assets/img/client-script-form.png)

