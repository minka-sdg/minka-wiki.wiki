# Rails app

## Gem options

- [omniauth-keycloak](https://github.com/ccrockett/omniauth-keycloak)
- [omniauth-keycloak-openid](https://github.com/ayerdines/omniauth-keycloak-openid) (older)

## Affected views

We need to remove inputs where the email and password can be modified (such as profile edit), as the would be modified in the keycloak edit page.

## Affected models

```
user.rb
```
We will need to track in some way that in what "phase" of IDP integration it's in. In the future we will need to empty data like password related fields. We need to prevent to modify email and password fields.

## Affected controllers

### Sign in:

```
users/sessions_controller#new
users/sessions_controller#create
```
Would be replaced by the IDP own login page.

We have Users::OmniauthCallbacksController class that handles the callback from the IDP, but it should be reviewed and extended because we need to ensure that IDP have email, password and user_id.

### Sign out:

```
users/sessions_controller#destroy
```
Would be replaced by the IDP own logout endpoint.

### Password reset:
```
users/passwords_controller#new
users/passwords_controller#create
users/passwords_controller#edit
users/passwords_controller#update
```
Would be replaced by the IDP own password reset page.

### Sign up:

```
users/registrations_controller#new
users/registrations_controller#create
```
Would be replaced by the IDP own registration page.

### Suspend:

```
users_controller#suspend
users_controller#unsuspend
```
⚠️ Ideally, this should be blocked at the sign in action in the IDP.

### User deletion.
```
users_controller#destroy
```
Would be replaced by the IDP own delete user endpoint, but we will need to handle some deletion user logic (transfer observations to another user, etc).

# Node app

_Work in progress..._