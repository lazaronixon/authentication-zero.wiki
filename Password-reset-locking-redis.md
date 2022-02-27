```
# Use Redis adapter to run Action Cable in production
gem "redis", "~> 4.0"

# Use Kredis to get higher-level data types in Redis [https://github.com/rails/kredis]
gem "kredis"
```

`$ bundle install`

`$ rails kredis:install`

```ruby
class PasswordResetsController < ApplicationController
  skip_before_action :authenticate

  before_action :require_locking, only: :create

  ...

  private
    def require_locking
      PasswordResetLock.lock_on(request.remote_ip, wait: 1.hour, attempts: 10) do
        redirect_to new_password_reset_path, alert: "You've exceeded the maximum number of attempts"
      end
    end
end
```

```ruby
class PasswordResetLock
  def self.lock_on(ip_address, wait:, attempts:, &block)
    counter = Kredis.counter("password_reset_lock_counter:#{ip_address}", expires_in: wait)
    counter.increment

    if counter.value > attempts
      yield
    end
  end
end
```