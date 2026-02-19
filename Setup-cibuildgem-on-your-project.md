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




