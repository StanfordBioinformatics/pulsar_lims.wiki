Welcome to the rails_snyder_encode wiki!

## The User model
All models should be related to the User model in order to keep track of the creator of each record in the database. 


## Guide for creating a new model
Given a new model named "Biosample", for example, the following steps will set up the appropriate relationship between the Biosample and User models:

1. Add a "belongs_to :user" relationship in the _new_ model.
2. Add a "has_many :biosamples" relationship in the _user_ model.
3. Add a _user_ attribute in the Biosample model to serve as the foreign key for the User model:
  * rails g migration add_user_to_biosample user:references
  * rake db:migrate  

In the biosample.rb, add the Pundit policy class:
```
  def self.policy_class
    ApplicationPolicy
  end 
```