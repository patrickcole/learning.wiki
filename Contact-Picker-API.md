# Contact Picker API

- Provides the ability to access user's contacts for use in web applications
- Will only work on secure (`https`) domain

## Check for Availability

```js
const supportsContacts = ('contacts' in navigator && 'ContactsManager' in window);
```

## Access Contacts

- Done via a `Promise`, being that the task is asynchronous
- Can be done via `async/await` if prefer using that pattern

```js
navigator.contacts.select(["name", "tel"])
  .then(contacts => console.log(contacts))
  .catch(console.error);

// => [{ "name": ["Phil Nash"], "tel": ["+61412345678", "+447123456789"]}]
```

-----

## Sources

- [An introduction to the Web Contact Picker API](https://dev.to/twilio/an-introduction-to-the-web-contact-picker-api-43ap)
