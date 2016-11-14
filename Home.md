# Welcome to the cs169-cucec wiki!

## Set up Development
1. run `git clone git@github.com:gavinksong/cs169-cucec.git`
1. change directory to _cs169-cucec_
1. run `bundle install --without production`
1. run rake db:schema:load
1. run `rails server` (local) or _rails server -p $PORT -b $IP (c9 IDE) _


## Running Tests 
**(best practice to use bundle exec before all the following commands)**
### all tests
`rake`

### cucumber tests
`run rake cucumber`

**for specific feature files**
run `cucumber feature/admin_upload.feature`

**for specific tags**
run `cucucmber --tags @all_mentor_tests`

### rspec tests
run `rake rspec`

**for specific spec files**
run `rspec spec/mentors_contoller_spec.rb`

**for specific lines**
run `rspec spec/mentors_contoller_spec.rb:15`

### for testing automation
`guard`


## Submitting Pull Requests
1. After pushing feature/bug/release branch
1. navigate to cs169-cucec and click
1. add a title and description
1. assign a fellow team member to review the PR