## Core engine[Engine name: Core]

1. Add all the gems dependencies to the core engine. Ex: simple_form, devise, and others

Note: Make sure you install [simple_form](https://github.com/plataformatec/simple_form) before devise

2. Create your signup pages on the core engine:

For devise: follow these instructions: https://github.com/plataformatec/devise/wiki/How-To:-Use-devise-inside-a-mountable-engine.

add **require "devise"** on lib/ENGINE_NAME.rb
and include this http://stackoverflow.com/questions/12913737/rails-mountable-engine-and-devise

Do all the configurations first then run devise one time 

**Then generate the views**

NOTE!! You will need to include **require 'simple_form'** in /lib/YOUR_ENGINE/engine.rb right after **module** definition


3. Adding custom fields to engine:

rails g migration add_months_to_**host_engine1**_users month:string

add config.scoped_views = true to config/initializers/devise.rb

## Ecommerce Engine [Engine name: Shopping]

https://guides.spreecommerce.com/release_notes/spree_1_0_0.html

