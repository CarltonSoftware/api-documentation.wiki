Along with the api, we also provide some supplementary iFrame products which can be integrated into a website, these are:

1. A newsletter unsubscribe form
2. An Owner area
3. A customer area

Please note, before you embed these, there is a small amount of configuration required so please get in touch us before you start using these.

We will now go through each of the different products in more detail.  Where you see {yourbrandcode} in code examples, you will need to replace with your own api brandcode (which is the first two letters in your api connection url).  As a test, 'zz' can be used which will connect the iframe to our test api.

## Newsletter unsubscribe
This iFrame provides simple functionality for customers to unsubscribe from your tabs database, unticking the `on mailing list` option. Using the following html code, you can embed a this form onto a website:

```
<iframe src="https://{yourbrandcode}.iframe.carltonsoftware.co.uk/tabs-unsubscribe-iframe/"></iframe>
```

## Owner Area
This iFrame provides a system for cottage owners to login, view property details, bookings and make bookings on their properties.  Using the following html code, you can embed a this form onto a website:

```
<iframe src="https://{yourbrandcode}.iframe.carltonsoftware.co.uk/tabs-owner-iframe/"></iframe>
```

## Balance Payment Area
This iFrame provides a system for customers to login, view their booking and pay any outstanding deposit or balance. Using the following html code, you can embed a this form onto a website:

```
<iframe src="https://{yourbrandcode}.iframe.carltonsoftware.co.uk/tabs-balance-payment-iframe/"></iframe>
```

Please note, the balance payment iframe uses the sagepay inframe system to take payments, therefore a valid sagepay account will need to be present and the ip address of 109.169.50.47 added into the account.