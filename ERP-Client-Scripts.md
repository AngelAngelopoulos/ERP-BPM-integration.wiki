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

### Form Events

Here are the list of the most common Form Events used:
* _**setup**_ - triggered once the form is created for the first time
* _**before_load**_ - triggered before the form is about to load
* _**onload**_ - 
* _**refresh**_ - 
* _**onload_post_render**_ - 
* _**validate**_ - 
* _**before_save**_ - 
* _**after_save**_ - 
* _**before_submit**_ - 
* _**on_submit**_ - 
* _**before_cancel**_ - 
* _**after_cancel**_ - 
* _**timeline_refresh**_ - 
* _**{fieldname}_on_form_rendered**_ - 
* _**{fieldname}**_ - 

## Client Scripts

Client Scripts are Custom Form Scripts that were written for a specific logic used in a site.

### Create a Client Script

To create a new Client Script to be used it´s neccessary to access the frappe framework, right in there the following steps are:

**Home > Customization > Client Script > Click the "New" option**

![Client Script creation example](https://frappeframework.com/docs/assets/img/client-script-form.png)

