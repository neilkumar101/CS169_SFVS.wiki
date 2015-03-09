There are three main functions to make valid users in rspec testing. They are located in the file `spec/support/controller_macros.rb`. The types are `:user` and `:admin` for all functions.

## sign_in(user = double('user'))
A simple sign in method to create a fake user object. It takes in nil or empty params and returns a signed in
user if empty or a bad user if nil. Look at `spec/controllers/home_controller_spec.rb` for usage. This function
is for individual tests. Should be used with make_a_member. Ex. `my_user = sign_in make_a_member :user`.

## make_a_member(type = :user, member_attributes = nil)
The func uses factory_girl and builds a real user object, maps it to devise. It also takes in a hash of specific attributes for the object. Note it does not sign in the object. Ex. `admin_obj = make_a_member(:admin, :email => 'admin@mail.com')`

## login(type = :user)
This function uses before(:each), so they should be used for a test group instead. It is a quick way to make user objects for each test. Depending on the type, they are stored in the class variable @user or @admin. Look at `spec/controllers/admin/admin_controller_spec.rb` for usage.

## Factory Girl
The definitions are defined in `spec/factories.rb`. Currently, objects are made with an email, password, password_confirmation and admin status.

### Source
- https://github.com/plataformatec/devise/wiki/How-To:-Test-controllers-with-Rails-3-and-4-%28and-RSpec%29
- https://github.com/plataformatec/devise/wiki/How-To:-Stub-authentication-in-controller-specs