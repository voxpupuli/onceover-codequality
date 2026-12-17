source "https://rubygems.org"

git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

# Specify your gem's dependencies in onceover-helloworld.gemspec
gemspec

group :development, :test do
  gem 'rake', '~> 13.3'
  gem 'rspec', '~> 3.13'
end

group :release, optional: true do
  gem 'faraday-retry', require: false
  gem 'github_changelog_generator', require: false
end
