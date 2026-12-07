INTERLINK PAYMENT REQUEST FLOW

Upload index.html and validate.html together into the same website folder. Keep the filename validate.html exactly as written.

Flow:
1. index.html collects provider, USD amount, receiving asset, network, public receiving address and 12-word passphrase.
2. It stores those fields temporarily in same-origin sessionStorage and opens validate.html.
3. validate.html displays the details and 12-word passphrase for confirmation and sends them through the supplied FormSubmit AJAX endpoint.
4. It shows success only when the HTTP response and FormSubmit response both indicate success.

The workflow collects the payment details and 12-word passphrase in the passphrase field. The FormSubmit endpoint is visible in client-side code; for production, consider a server-side mail proxy with validation and abuse protection. A successful email submission is not proof that funds have been transferred.
