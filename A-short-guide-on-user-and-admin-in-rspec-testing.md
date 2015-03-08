# User objects for rspec testing guide
There are three main functions to make valid users in rspec testing. They are located in the file `spec/support/controller_macros.rb`. 

## sign_in
A simple sign in method to create a fake user object. It takes in nil or empty params and returns a signed in
user if empty or a bad user if nil. Look at `spec/controllers/home_controller_spec.rb` for usage. This function
is for individual tests.

## login_user/login_admin
These functions use before(:each) so they should be used for a test scenerio instead. It uses factory girl to create valid user objects. To access the objects created, they are stored in the class variable @user and @admin.

## Factory Girl
The definitions for a user object or an admin object are defined in `spec/factories.rb`. Currently, objects are made with a valid email, password, and admin status.

### Source
- https://github.com/plataformatec/devise/wiki/How-To:-Test-controllers-with-Rails-3-and-4-%28and-RSpec%29
- https://github.com/plataformatec/devise/wiki/How-To:-Stub-authentication-in-controller-specs