#### NF3: An administrative query shall take no longer than one second to complete on 500 kb/s bandwidth.

#### NF4: After a successful purchase of the item(s) from Pardiralli web store a notification of the transaction must be sent after no more than 5 minutes after the purchase.

#### NF9: CSS files written by developers shall have no more than 5 CSS errors measured by the W3C CSS Validation Service.

We used [this validator](https://jigsaw.w3.org/css-validator/) for CSS validation. 
As _main.css_ was the only CSS file written by the developers, only that was tested with the validator.

Only the following error for line 285 was given by the validator:

**Sorry, the at-rule @-webkit-keyframes is not implemented.** 

