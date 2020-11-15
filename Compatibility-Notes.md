Whereable works with Ruby 2.3.0 and ActiveRecord 4.1.0 or newer, but there's a conflict with Rails &lt; 4.1.6:
* actionmailer 4.1.5 depends on mail '~> 2.5.4'
* mail 2.5.x depends on treetop '~> 1.4.8'
* Whereable depends on treetop '>= 1.5.1'