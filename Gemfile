source 'https://rubygems.org'
git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?("/")
  "https://github.com/#{repo_name}.git"
end

gem 'base64', '~> 0.2.0'
gem 'mutex_m', '~> 0.2.0'
gem 'rails', '~> 8.1'
gem 'puma', '~> 8.0', '>= 8.0.5'
gem 'terser', '~> 1.2'
gem 'jquery-rails', '~> 4.6'
gem 'jbuilder', '~> 2.12'

# Rails 7.2でアセットパイプラインを有効にする
gem 'sprockets-rails', '~> 3.4', '>= 3.4.2'
gem 'sprockets', '~> 4.2', '>= 4.2.1'
gem 'dartsass-sprockets', '~> 3.0'

group :development, :test do
  gem 'byebug', '~> 11.1', '>= 11.1.3', platform: :mri
end
group :development do
  gem 'web-console', '~> 4.2', '>= 4.2.1'
  gem 'listen', '~> 3.9'
  gem 'spring', '~> 4.2', '>= 4.2.1'
  gem 'spring-watcher-listen', '~> 2.1'
end
gem 'tzinfo-data', '~> 1.2024', '>= 1.2024.1', platforms: [:mingw, :mswin, :x64_mingw, :jruby]
gem 'bootstrap-sass', '~> 3.4', '>= 3.4.1'
gem 'mysql2', '~> 0.5.6'
group :development do
  gem 'better_errors', '~> 2.10', '>= 2.10.1'
  gem 'pry-rails', '~> 0.3.9'
end
gem 'c3-rails', '~> 0.4.18'
gem 'kaminari', '~> 1.2', '>= 1.2.2'
gem 'clipboard-rails', '~> 1.7', '>= 1.7.1'
gem 'rack-health', '~> 0.1.2'
gem 'sisimai', '~> 5.8', '>= 5.8.0'

gem 'omniauth', '~> 2.4', '>= 2.4.2'
gem 'omniauth-google-oauth2', '~> 1.1', '>= 1.1.2'

gem 'momentjs-rails', '~> 2.29', '>= 2.29.4.1'
gem 'bootstrap3-datetimepicker-rails', '~> 4.17', '>= 4.17.47'
gem 'execjs', '~> 2.10'

gem 'csv', '~> 3.3'

# rdoc 8 no longer depends on psych. Without this line psych leaves Gemfile.lock
# and the app silently falls back to the older psych bundled with Ruby.
gem 'psych', '~> 5.5', '>= 5.5.4'
