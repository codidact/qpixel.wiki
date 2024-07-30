# Backend

## Authentication

### Devise

#### Overview

Source repository: https://github.com/heartcombo/devise

#### Using custom layouts for views

ref: https://github.com/heartcombo/devise/wiki/How-To:-Create-custom-layouts

Use `layout` to override the default one for a single controller (extending from `Devise::RegistrationsController`).<br />
If needed, it can also be constrained with `only` to a subset of views:

```ruby
class Users::RegistrationsController < Devise::RegistrationsController
  layout 'without_sidebar', only: :edit
end
```