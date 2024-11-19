The Jenkins [GitLab Plugin](https://github.com/jenkinsci/gitlab-plugin) and [GitLab Branch Source Plugin](https://github.com/jenkinsci/gitlab-branch-source-plugin) will be installed by default on every Jiro instance (yours might need to be redeployed). The GitLab integration should work similar to the integration with GitHub and the respective plugins, yet some naming/functionality might be different or missing.

Please let us know if you want to use GitLab with Jenkins and [open a HelpDesk issue](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/new). We will help you set up the integration on your Jenkins instance.

Here is what we will do:
* create a GitLab bot user
* create a GitLab API token
* set up a webhook that can trigger builds on pushes or merge requests