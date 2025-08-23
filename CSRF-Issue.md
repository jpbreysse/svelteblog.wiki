Modif de svelte.config.js

he CSRF protection is rejecting your form submission because there's a mismatch between:

The Origin header in the request
The expected origin based on the Host header

This commonly happens when:

Accessing via localhost vs 127.0.0.1
Different ports between dev and production
Reverse proxy configurations
Docker networking issues