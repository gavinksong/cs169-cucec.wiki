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
run `cucumber` or `rake cucumber`

run `cucumber feature/admin_upload.feature` for specific feature files

run `cucumber --tags @all_mentor_tests` for specific tags

### Rspec tests
run `rspec --color`

run `rspec spec/mentors_contoller_spec.rb` for specific spec files

run `rspec spec/mentors_contoller_spec.rb:15` for specific lines

### Testing automation
run `guard` (watches for changing files and reruns the tests)


## Submitting Pull Requests
1. After pushing into a feature/bug/release branch
1. Navigate to main page for cs169-cucec and click > Compare & pull request
1. Add a _Title_ and _Description_
1. Assign a fellow team member to review the PR
1. Click > Create pull request