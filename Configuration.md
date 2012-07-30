CI-Eye stores its configuration in a series of files held in the `.ci-eye` directory located in the home directory of the user who is running the server.  When you first start CI-Eye, it creates a default set of configuration files that serve as an example for you to edit.  Unless otherwise mentioned, updates to these files will not require the CI-Eye server to be restarted.

## Views
CI-Eye is designed around the concept of views, each of which is intended to be radiated independently.  A given view can contain information aggregated from multiple Continuous Integration servers.

Views are configured in the `views.txt` file, and are presented in a menu on the welcome page of your CI-Eye server.  The sample views file looks like this:

```text
[CI-Eye Demo]
DEMO||Product_Alpha
DEMO||Product_Zappa

[Public Live]
JENKINS|http://ci.jenkins-ci.org|Jenkins core
HUDSON|http://hudson.magnolia-cms.com|Main (trunk, branches, and alternative builds)
TEAMCITY|http://teamcity.jetbrains.com|Gradle
TEAMCITY|http://teamcity.codebetter.com|CI-Eye
```
This file configures two views, the first being a demonstration view and the second being a more realistic view that combines some well-known publicly accessible CI servers.

A view is configured with a name, which forms both the menu entry on the CI-Eye welcome page, and the URL to access the corresponding radiator.  In the configuration file, a view name appears in square brackets like this: `[My View Name]`.

Immediately following a view name are one or more lines defining the content for that view.  Each of these lines follows a three-part structure, with each part separated with a pipe `|` character:
  1. The type of CI server to talk to (one of `HUDSON`, `JENKINS`, or `TEAMCITY`)
  2. The **base** URL of the CI server to talk to. This should **not** include a trailing slash.
  3. The name of the view/project to radiate build data for. Different CI servers have various names for this concept, but will have some way to identify a collection of related build targets.

## Pictures
CI-Eye is very keen that you display pictures for your committers, so that passers-by can see who is checking in.  This really gives a sense of what is going on in the codebase, and helps teams to gel.

Pictures are configured in the `pictures.txt` file, and served from the `pictures` sub-directory.  The sample pictures file looks like this:
```text
[vlad.png]
Vlad the Impaler
vlad
vimpaler
dracula

[stupid.png]
-stupid-
stupid

[gravatar:john.doe@domain.com]
john

[doh.png]
-doh-

[all-green.gif]
-all-green-
```

## Logging