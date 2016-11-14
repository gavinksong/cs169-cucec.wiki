# Welcome to the cs169-cucec wiki

## Set up Development
1. run `git clone git@github.com:gavinksong/cs169-cucec.git`
1. change directory into **cs169-cucec**
1. run `bundle install --without production`
1. run `rake db:schema:load`
1. run `rails server`(local) or `rails server -p $PORT -b $IP`(c9 IDE)


## Running Tests 
**Best practice to use `bundle exec` before all the following commands**
### All tests
run `rake`

### Cucumber tests
run `rake cucumber`

run `cucumber feature/admin_upload.feature` for specific feature files

run `cucumber --tags @all_mentor_tests` for specific tags

### Rspec tests
run `rake spec`

run `rspec spec/mentors_contoller_spec.rb` for specific spec files

run `rspec spec/mentors_contoller_spec.rb:15` for specific lines

### Testing automation
run `guard`
watches for changing files and reruns the tests


## Submitting Pull Requests
1. After pushing into a feature/bug/release branch
1. navigate to main page for cs169-cucec and click > **New pull request**
1. add a _title_ and _description_
1. assign a fellow team member to review the PR
1. click > Create pull request