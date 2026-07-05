source "https://rubygems.org"

# GitHub Pages uses a specific, pinned set of gem versions.
# Using the github-pages gem keeps your local build identical to
# what GitHub will actually build, avoiding version-mismatch surprises.
gem "github-pages", group: :jekyll_plugins

group :jekyll_plugins do
  gem "jekyll-feed"
end

# Windows/JRuby compatibility (safe to leave in on all platforms)
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw]
