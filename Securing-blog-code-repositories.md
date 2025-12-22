## Keeping Developer Blog code repositories updated

If your code uses any managed dependencies via [Composer](https://getcomposer.org/) or [npm](https://www.npmjs.com/), you are required to enable [Dependabot](https://github.com/dependabot) workflows on the repository you create in the wptrainingteam GitHub organization. This ensures that any dependencies used in these repositories are kept up to date, minimizing the chance of security issues. Dependabot can be configured to regularly check for updates and create pull requests to update the dependencies, notify you to review and merge the pull request, or automatically merge it on your behalf.

To ensure Dependabot is correctly enabled and configured, please make sure to follow the following steps.

- [ ] (required) [Enable branch protection rules](https://make.wordpress.org/training/handbook/training-team-how-to-guides/securing-wp-training-team-repositories/configure-dependabot-for-your-repository/#enabling-branch-protection-rules) on the default branch of your repository. 
- [ ] (required) [Add the Dependabot configuration](https://make.wordpress.org/training/handbook/training-team-how-to-guides/securing-wp-training-team-repositories/configure-dependabot-for-your-repository/#creating-the-dependabot-configuration) to your repository.
- [ ] (optional) Add the [auto-approve and auto-merge workflows](https://make.wordpress.org/training/handbook/training-team-how-to-guides/securing-wp-training-team-repositories/configure-dependabot-for-your-repository/#creating-the-auto-approve-and-auto-merge-workflow).
 
In some cases, the auto-merge workflow might fail due to conflicts. [In such cases, you will need to manually review and merge the pull requests created by Dependabot.](Auto-merge failures and merge conflicts)
