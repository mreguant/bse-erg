# To build files
JEKYLL_ENV=production bundle exec jekyll build

# To see online
bundle exec jekyll build
bundle exec jekyll serve

# Using docker
cd ~/Documents/GitHub/erc-enecml-dev && \
docker run --rm -it --platform linux/amd64 \
  -p 127.0.0.1:4000:4000 \
  -v "$PWD:/site:ro" \
  -v "$PWD/_site:/output" \
  -v erc-enecml-gems:/usr/local/bundle \
  -w /site \
  -e BUNDLE_FROZEN=true \
  ruby:3.4.13-bookworm \
  sh -c 'bundle install && bundle exec jekyll serve --host 0.0.0.0 --force_polling --disable-disk-cache --destination /output'

  cd ~/Documents/GitHub/erc-enecml-dev && \
docker run --rm --platform linux/amd64 \
  -v "$PWD:/site:ro" \
  -v "$PWD/_site:/output" \
  -v erc-enecml-gems:/usr/local/bundle \
  -w /site \
  -e BUNDLE_FROZEN=true \
  -e JEKYLL_ENV=production \
  ruby:3.4.13-bookworm \
  sh -c 'bundle install && bundle exec jekyll build --disable-disk-cache --destination /output'