# Welcome to the cs169-cucec wiki

## Set up Development
```
git clone git@github.com:gavinksong/cs169-cucec.git
cd cs169-cucec
bundle install --without production
bundle exec rake db:migrate
bundle exec rails s
```

## Running Tests 
**Best practice to use `bundle exec` before all the following commands**
### All tests
run `rake`

### Cucumber tests
```
bundle exec cucumber
bundle exec cucumber path/to/file.feature    # for specific feature files
bundle exec cucumber --tags @tagname         # for specific tags
```

### Rspec tests
```
bundle exec rspec --color
bundle exec rspec path/to/file.rb for        # for specific rspec files
bundle exec rspec path/to/file.rb:15         # for specific lines
```

### Testing automation
run `guard` (watches for changing files and reruns the tests)

## Submitting Pull Requests
1. After pushing into a feature/bug/release branch
1. Navigate to main page for cs169-cucec and click > Compare & pull request
1. Add a _Title_ and _Description_
1. Assign a fellow team member to review the PR
1. Click > Create pull request