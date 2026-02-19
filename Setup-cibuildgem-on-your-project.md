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

### Triggering the workflow

Once the workflow lands on the default branch of your repository, visit the GitHub action page at `https://github.com/<replace with your repository>/actions/workflows/cibuildgem.yaml` and you'll be able to trigger it manually.

<img width="1129" height="218" alt="image" src="https://github.com/user-attachments/assets/1d1d609b-4437-4feb-a47d-e7c2bce081ac" />



