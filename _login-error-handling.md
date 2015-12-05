##Login Error Handling

1. To start: the `modext/sections/login.js` is hard-coded to set focus on `modx-login-username`

This is a problem b/c:
  A. there are 2 forms on the page and error messages for both.
  B. The Error Message can not be focused for Screen readers or even easier keyboard navigation.

2. The "Forgot Your Login" Form is still hidden if you error and the page refreshes.

3. No `aria-invalid=true` properties are set to the correct form.

---

This is fixed for the project via [Issue #23](https://github.com/modxcms/a11y/issues/23)

This is front end ARIA elements are fixed for the **core** via [PR #12794](https://github.com/modxcms/revolution/pull/12794)

---

###Core Solution

A core solution would be to send back the `$error_message` placeholder along with a `$form_error` placeholder, this would be done on `manager/controllers/default/security/login.class.php`. This would eliminate the need to use `Ext.state.manager` to record which form was submitted.

It essentially would not effect anything else since it's just a new placeholder. 

The a11y project goes on to hide the *Login Form* if the *Forgot Form* was triggered for easier Tab Navigation.
