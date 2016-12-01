Add the following to your .bash_profile for each curl access to docker: `alias dcurl="curl --unix-socket /var/run/docker.sock"`

Save [this gist](https://gist.github.com/mlilback/90989d79b0d4b19dc4585a33fba65079) as `bbjson`. It requires the cpan module `Cpanel::JSON::XS`. Then you can run `dcurl http:/images/json | bbjson images` and get the pretty-printed json in a new bbedit window.
