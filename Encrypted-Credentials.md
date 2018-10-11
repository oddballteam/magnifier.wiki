## Encrypted Credentials in Rails 5.2

Rails 5.2 introduces [encrypted credentials](https://guides.rubyonrails.org/5_2_release_notes.html#credentials), which eventually will fully replace `config/secrets.yml`. This change affects the development & deployment processes.

Some key differences between `secrets.yml` approach and Rails 5.2 credential management: 

- Credentials are now **encrypted locally** into `config/credentials.yml.enc` rather than configured in environment variables.
- A new key for encryption (`config/master.key`) is now required to encrypt/decrypt. **This key is not to be committed to the repository!** (It will be ignored by default in git.) 
- Configuring credentials is now done with the command `bin/rails credentials:edit`
- Credentials are accessed within the application with `Rails.application.credentials.name_of_credential`

### Development 
For development purposes, a new developer will need to obtain a copy of the key. This can be shared via a tool like [One Time Secret](https://onetimesecret.com/), or via other secure channels (Keybase, encrypted email, etc). **Do NOT share this key over Slack or plaintext**. 

### Deployment
`config/master.key` must be copied to production server in order for the application to access credentials.
This can happen in one of two ways:
  - Copy directly to production securely using `scp` or `sftp`.
  - The key can be injected via an environment variable - `RAILS_MASTER_KEY`


#### Sources/References:
* [Rails 5.2 Credentials Cheat Sheet](https://blog.eq8.eu/til/rails-52-credentials-tricks.html)
* [Rails 5.2 release notes](https://guides.rubyonrails.org/5_2_release_notes.html#credentials)
* [Engine Yard - Encrypted Credentials on Rails 5.2](https://www.engineyard.com/blog/rails-encrypted-credentials-on-rails-5.2)