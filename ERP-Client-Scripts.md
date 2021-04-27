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

## Client Scripts

Client Scripts are Custom Form Scripts that were written for a specific logic used in a site.

### Create a Client Script



