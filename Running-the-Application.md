## Docker :whale:

**NOTE:** The docker implementation is a WIP. See [#29](https://github.com/oddballio/magnifier/issues/29)

**Requirements**

- `docker -v 18.0.6` or greater

#### Instructions

1.  Clone the repository:
 `git clone git@github.com:oddballio/magnifier.git && cd magnifier`

1.  Run the containerized application
  `docker-compose up`

1. Configure encrypted credentials master key
    * Obtain key from developer
    * Add to appropriate file/location

1.  You're done! View application at http://localhost:3000


***


## Local Installation :open_file_folder:

**Requirements:**

- `ruby -v 2.5.1` or greater 
  * Use a Ruby version manager like [RVM](https://rvm.io/rvm/install) or [rbenv](https://github.com/rbenv/rbenv) for great success! :trophy:
- `psql -v 9.6` or greater

### Instructions

1.  Clone the repository:
 `git clone git@github.com:oddballio/magnifier.git && cd magnifier`

1.  Install the application and dependencies
    * `bundle install` -- Install ruby gems and their dependencies
    * `yarn install` - Install frontend dependencies

1. Configure encrypted credentials master key
    * Obtain key from developer
    * Add to appropriate file/location

1. Start the application server
  `bin/rails s`

1.  You're done! View application at http://localhost:3000
