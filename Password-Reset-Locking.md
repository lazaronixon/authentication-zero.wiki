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
class PasswordResetLock < ApplicationRecord
  def self.lock_on(ip_address, wait:, attempts:, &block)
    record = PasswordResetLock.find_or_create_by(ip_address: ip_address)

    if record.locked_at.nil?
      record.update!(attempts: record.attempts + 1)
      record.update!(locked_at: Time.current) if record.attempts >= attempts
    elsif record.locked_at < wait.ago
      record.update!(attempts: 1, locked_at: nil)
    else
      yield
    end
  end
end
```

```ruby
class CreatePasswordResetLocks < ActiveRecord::Migration[7.0]
  def change
    create_table :password_reset_locks do |t|
      t.string   :ip_address, null: false
      t.integer  :attempts,   null: false, default: 0

      t.datetime :locked_at
    end

    add_index :password_reset_locks, :ip_address, unique: true
  end
end
```

