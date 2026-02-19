### Install the cibuildgem gem locally

```sh
$ gem install cibuildgem
```

### Generate a GitHub workflow suited for your gem

> [!NOTE]
> The cibuildgem CLI has a command to generate a GitHub workflow to run the compilation and publish gems with precompiled binaries.

```sh
$ cibuildgem ci_template
```

This command will read the `gemspec` file of the gem and determine for which ruby version the gem needs to be compiled against.
The workflow generated should work for most gems, but you can tweak it according to your gem needs (i.e. if you'd like to export environment variables or your gem needs specific packages).

Commit the `.gitub/cibuildgem.yaml` file and push the changes on your GitHub repository.

### Prepare your gem to load the right binary

Precompiled binaries are only compatible for a specific ruby version. E.g. a binary compiled for Ruby 3.4, can't be
used by users on Ruby 3.3.

Due to a limitation on the RubyGems specification, it's not possible to publish gem with binary specific for a Ruby version.
So to workaround this issue, cibuildgem packages a "fat gem". That is a gem that contains multiple binaries compiled against different Ruby version. At runtime, your gem would need to require the right binary.

```ruby
# For instance if the gem used to require the binaries like this:
require "nemesis/nemesis"

# Then you'll need to change it for the below code

begin
  # Load the precompiled version of the library
  ruby_version = /(\d+\.\d+)/.match(RUBY_VERSION)
  require "nemesis/#{ruby_version}/nemesis"
rescue LoadError
  # It's important to leave for users that can not or don't want to use the gem with precompiled binaries.
  require "nemesis/nemesis"
end

```




