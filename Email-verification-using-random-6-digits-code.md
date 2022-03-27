app/models/user.rb
```ruby
class User < ApplicationRecord
  kredis_string :verification_token, expires_in: 2.days

  [...]
end
```

app/mailers/identity_mailer.rb

```ruby
class IdentityMailer < ApplicationMailer
  [...]

  def email_verify_confirmation
    @user = params[:user]
    @user.verification_token.value = rand.to_s[2..7]

    mail to: @user.email, subject: "Verify your email"
  end
end
```

app/views/identity_mailer/email_verify_confirmation.text.erb

```html+erb
Hey there,

This is to confirm that <%= @user.email %> is the email you want to use on your account. If you ever lose your password, that's where we'll email a reset link.

You must put the code below to confirm that you received this email.

<%= @user.verification_token.value %>

Have questions or need help? Just reply to this email and our support team will help you sort it out.
```

app/controllers/identity/email_verifications_controller.rb

```ruby
class Identity::EmailVerificationsController < ApplicationController
  [...]

  private
    def set_user
      @user = User.find_by(email: params[:email])

      if @user && @user.verification_token.value == params[:token]
        # Great, You're verified and the user set
      else
        render json: { error: "That email verification code is invalid" }, status: :bad_request
      end
    end
end
```