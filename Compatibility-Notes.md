Whereable needs Rails >= 4.1.6, or ActiveRecord >= 4.1.0 without Rails
* ActiveRecord < 4.1.0 doesn't have `enum`
* Rails < 4.1.6 conflicts on Treetop version
  * actionmailer 4.1.0 - 4.1.5 depends on mail '~> 2.5.4'
  * mail 2.5.x depends on treetop '~> 1.4.8'
  * whereable depends on treetop '>= 1.5.1'
