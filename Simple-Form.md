[Simple Form](https://github.com/plataformatec/simple_form)

Add to the gem file `gem 'simple_form' ` and run `bundle install`
Run the generator `rails generate simple_form:install` or if using bootstrap `rails generate simple_form:install --bootstrap`. Also be sure to add a copy of the Bootstrap assets on your application.

# Simple Form and Bootstrap Resources #

[Git hub documentation](https://github.com/rafaelfranca/simple_form-bootstrap)

[Video turoial](https://www.youtube.com/watch?v=4_4mEtlmAZ8)

# How to use #
By default simple_form contains label, hints, errors and the input itself when creating forms. 
```
<%= simple_form_for @user do |f| %>
  <%= f.input :username %>
  <%= f.input :password %>
  <%= f.button :submit %>
<% end %>
```
This will generate an entire form with labels for user name and password as well, and render errors by default when you render the form with invalid data (after submitting for example).

You can overwrite the default label by passing it to the input method. You can also add a hint, an error, or even a placeholder. For boolean inputs, you can add an inline label as well:
```
<%= simple_form_for @user do |f| %>
  <%= f.input :username, label: 'Your username please', error: 'Username is mandatory, please specify one' %>
  <%= f.input :password, hint: 'No special characters.' %>
  <%= f.input :email, placeholder: 'user@domain.com' %>
  <%= f.input :remember_me, as: :boolean %>
  <%= f.button :submit %>
<% end %>
```