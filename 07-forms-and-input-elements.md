# 07. HTML Forms and Input Elements

## 1. What is a form?
A form collects information from users and can send it to a server.

```html
<form action="/submit" method="post">
  <label for="full-name">Full name</label>
  <input type="text" id="full-name" name="fullName" required>

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <button type="submit">Send</button>
</form>
```

### Output

<form>
  <label for="demo-full-name">Full name</label>
  <input type="text" id="demo-full-name" name="fullName" required>

  <label for="demo-email">Email</label>
  <input type="email" id="demo-email" name="email" required>

  <button type="button">Send</button>
</form>

- `action`: destination for submitted data.
- `method`: commonly `get` or `post`.
- `name`: key used when the value is submitted.
- `required`: makes a value required by browser validation.

## 2. Common input types

| Type | Purpose |
|---|---|
| `text` | General short text |
| `email` | Email address |
| `password` | Masked text entry |
| `number` | Numeric input |
| `date` | Date selection |
| `checkbox` | Independent on/off choice |
| `radio` | One choice from a group |
| `file` | File selection |
| `tel` | Telephone number |
| `url` | Website address |
| `submit` | Form submission |

## 3. Labels
Connect a label to its input using matching `for` and `id` values.

```html
<label for="username">Username</label>
<input id="username" name="username" type="text">
```

### Output

<label for="demo-username">Username</label>
<input id="demo-username" name="username" type="text">

## 4. Select and textarea
```html
<label for="city">City</label>
<select id="city" name="city">
  <option value="quetta">Quetta</option>
  <option value="karachi">Karachi</option>
</select>

<label for="message">Message</label>
<textarea id="message" name="message" rows="4"></textarea>
```

### Output

<label for="demo-city">City</label>
<select id="demo-city" name="city">
  <option value="quetta">Quetta</option>
  <option value="karachi">Karachi</option>
</select>

<label for="demo-message">Message</label>
<textarea id="demo-message" name="message" rows="4"></textarea>

## 5. Group related controls
```html
<fieldset>
  <legend>Choose a contact method</legend>
  <label><input type="radio" name="contact" value="email"> Email</label>
  <label><input type="radio" name="contact" value="phone"> Phone</label>
</fieldset>
```

### Output

<fieldset>
  <legend>Choose a contact method</legend>
  <label><input type="radio" name="demo-contact" value="email"> Email</label>
  <label><input type="radio" name="demo-contact" value="phone"> Phone</label>
</fieldset>

## 6. Validation attributes
- `required`: value is required.
- `min` and `max`: numeric or date limits.
- `minlength` and `maxlength`: text length limits.
- `pattern`: regular-expression constraint.
- `placeholder`: short hint, not a replacement for a label.

Browser validation improves usability, but servers must validate submitted data too.
