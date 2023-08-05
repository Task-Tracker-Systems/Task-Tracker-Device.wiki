* peripheral driver by LVGL is not available (yet) with LVGL version ≥8
* LVGL may be configured using preprocessor macros or configuration file. Configuration file is preferred. Because CPP macros (compiler options in general) with PIO usually affect all compiled files. Separation of compiler options for different files is not without effort.
* Pros and cons of PIO...
* Branches in repository: `main` is for released versions, `develop` for the current development state new features are based upon. See also [git flow](https://nvie.com/posts/a-successful-git-branching-model/).