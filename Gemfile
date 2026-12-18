source "https://rubygems.org"

ruby ">= 3.3"

# Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
gem "jekyll", "~> 4.4"

gem "minimal-mistakes-jekyll", "~> 4.28"

# Silences the Faraday retry-middleware notice printed by jekyll-gist's octokit dependency
gem "faraday-retry"

# Required by liquid 4.x; no longer a default gem as of Ruby 3.4
gem "bigdecimal"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-archives", "~> 2.3"
  gem "jekyll-sitemap", "~> 1.4"
  gem "jekyll-include-cache", "~> 0.2"
  gem "jekyll-paginate", "~> 1.1"
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: [:windows, :jruby]

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.2", platforms: [:windows]
