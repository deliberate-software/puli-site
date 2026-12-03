source "https://rubygems.org"

# For previewing locally. GitHub Pages ignores this file when it builds the site
# from the branch, so it only needs to run here. This is the same Jekyll version
# GitHub Pages uses (3.10), without the github-pages gem, whose older releases
# don't install on current Ruby.
gem "jekyll", "~> 3.10"
gem "kramdown-parser-gfm"
gem "webrick"

# Old addresses forwarding to new ones (redirect_from in a page's front matter); GitHub Pages runs it too.
group :jekyll_plugins do
  gem "jekyll-redirect-from", "~> 0.16"
  gem "jekyll-sitemap", "~> 1.4"
end

# Part of Ruby's standard library before Ruby 3.4; Jekyll 3 still needs them.
gem "csv"
gem "base64"
gem "bigdecimal"
gem "logger"
