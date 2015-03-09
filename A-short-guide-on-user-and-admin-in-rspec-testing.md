There are three main functions to make valid users in rspec testing. They are located in the file `spec/support/controller_macros.rb`. The types are `:user` and `:admin` for all functions.

## sign_in(user = double('user'))
The method stubs the sign in process with the fake user object in the current test environment. Look at `spec/controllers/home_controller_spec.rb` for usage. Should be used with make_a_member. Ex. `my_user = sign_in make_a_member :user`. When used with nil, it makes it so that no user signed in the current environment. Ex. `sign_in nil` means make it so no user has signed in.

## make_a_member(type = :user, member_attributes = nil)
The func uses factory_girl and builds a real user object, maps it to devise. It also takes in a hash of specific attributes for the object. Note it does not sign in the object. Ex. `admin_obj = make_a_member(:admin, :email => 'admin@mail.com')`

## login(type = :user)
This function uses before(:each), so they should be used for a test group instead. It is a quick way to make user objects for each test. Depending on the type, they are stored in the class variable @user or @admin. Look at `spec/controllers/admin/admin_controller_spec.rb` for usage.

## Factory Girl
The definitions are defined in `spec/factories.rb`. Currently, objects are made with an email, password, password_confirmation and admin status.

### Source
- https://github.com/plataformatec/devise/wiki/How-To:-Test-controllers-with-Rails-3-and-4-%28and-RSpec%29
- https://github.com/plataformatec/devise/wiki/How-To:-Stub-authentication-in-controller-specs