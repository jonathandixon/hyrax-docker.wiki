# Using CAS with Hyrax

This page should help you get started with using the CAS docker container defined in this project.

This configuration uses the `omniauth-cas` gem and active-record session storage.

## Configuration

### Add Gems

```
gem 'activerecord-session_store'
gem 'omniauth-cas'
```

### Devise Config
Add the CAS omniauth provider to `config/initializers/devise.rb`

```rb
  # The CAS host should be the IP of your docker machine.
  config.omniauth(:cas, url: 'http://192.168.99.100:8080/cas', on_single_sign_out: proc do |request|
    # Delete the cas session from the database.
    session = ActiveRecord::SessionStore::Session.find_by_session_id(request.params[:session_index])
    session.destroy if session
  end)
```

### Session Store Config

Configure the session store to use active record. Edit `config/initializers/session_store.rb`

```
Rails.application.config.session_store :active_record_store, key: '_hyrax_session'
```

Create a active record table for the sessions:

```
class AddSessionsTable < ActiveRecord::Migration
  def change
    create_table :sessions do |t|
      t.string :session_id, :null => false
      t.text :data
      t.timestamps
    end

    add_index :sessions, :session_id, :unique => true
    add_index :sessions, :updated_at
  end
end
```

You should also consider adding a job the deletes old/expired sessions from the database.

### Routes

```rb
  # Devise User Authentication
  devise_for :users, controllers: { omniauth_callbacks: "users/omniauth_callbacks" }
  get 'users/auth/cas', to: 'users/omniauth_callbacks#passthru', as: 'new_user_session'
  devise_scope :user do
    get 'login', to: redirect('users/auth/cas')
    get 'logout', to: 'users/sessions#destroy', as: :destroy_user_session
  end
```

### Controllers

Create a controller to handle the CAS callback routes, `app/controllers/users/omniauth_callbacks_controller.rb`.

```
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  def cas
    @user = User.find_by_uid(request.env["omniauth.auth"].uid)

    # This only allows previously registered users to login.
    # If you want to create accounts for new users automatically,
    # then you can add that logic here.
    return unless @user

    sign_in_and_redirect @user, event: :authentication # this will throw if @user is not activated
    set_flash_message(:notice, :success, kind: "CAS") if is_navigational_format?
  end

  def failure
    redirect_to root_path
  end
end
```

Create a controller to handle single sign out and sessions. `app/controllers/users/sessions_controller.rb`

```
module Users
  class SessionsController < Devise::SessionsController
    def destroy
      # Delete Session
      if signed_in?(resource_name)
        sign_out(resource_name)
      else
        reset_session
      end

      # Redirect to Cas Logout
      strategy = OmniAuth::Strategies::CAS.new(nil, url: 'http://192.168.99.100:8080/cas')
      service_url = root_url + 'auth/cas/callback'
      full_logout_url = strategy.cas_url + strategy.append_params('/logout', service: service_url)
      redirect_to full_logout_url
    end

    private

      def verify_signed_out_user; end
  end
end
```

### User Model

Add the cas omniauth provider to the `User` model:

```
devise :trackable, :timeoutable, :omniauthable, omniauth_providers: [:cas]
```

## Known Issues

- Single Sign Out may not fully work.
- Sidekiq Job Queue UI resets the user's session. Effectively, logging the user out of the application.