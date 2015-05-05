Coveralls.net can be used to publish coverage on pull requests through github. However for security reasons Appveyor secure variables are unavailable during a Pull Request build.  This means that you will need to add guarded checks around your coveralls.net code, if you have your `COVERALLS_REPO_TOKEN` in a secure variable (which is recommended).

### Disabling Coveralls.net for Pull Requests ###

If you are using PSake for your builds, you can use a precondition on the `env:APPVEYOR_PULL_REQUEST_NUMBER` variable to only run coveralls if you are not on a pull request.

    task coveralls -precondition { return -not $env:APPVEYOR_PULL_REQUEST_NUMBER }{
        exec { & $coveralls ... }
    }

### Insecure Coveralls.io token for Pull Requests ###

You may not be worried about securing your token. maybe you have a private repository or are using GitHub Enterprise, or maybe the nature of your project means you can accept the consequences.  If this is the case you can still publish coverage over your Pull Requests. Either put your token straight into your build script, or leave it insecure in your environment section on your `appveyor.yml` file.