# Release Process

See also: [TAE Release Process](https://vimeo.com/781462101) video.

## Code Freeze and QA

Announce a code freeze and start QA process. At this time, no new code should be merged other that what is needed to address blockers identified during QA and things needed for the release process itself. QA can be performed against the [dev site](https://tae-dev.inclusivedesign.ca/en).

Once QA has completed and all blockers for the release addressed, the release process can continue.

## Check Milestone for Current Release

Make sure that all of the [issues](https://github.com/accessibility-exchange/platform/milestones) for the current [milestone](https://github.com/accessibility-exchange/platform/milestones) have been completed. If there are any open issues, either complete them or move to another milestone as needed. Once all of the issues for the milestone have been completed, close the milestone.

## Sync Localization Files from CrowdIn

Make sure that all translations have been synced to the repository. 

1. Go [CrowdIn](https://crowdin.com/project/tae) (requires an account with access to the TAE project)
2. Go to Integrations > GitHub
3. Click "Sync Now" to force sync any changes from CrowdIn to the GitHub repository

If there are any changes, in a few minutes a branch with the changes will be pushed to the repo and an PR generated against the `dev` branch with the changes. This will need to be merged into the GitHub repo.

## Update Version Number in Composer File

In the [`composer.json`](https://github.com/accessibility-exchange/platform/blob/dev/composer.json) file, update the version number to what the new release will be. This version update needs to be committed to the `dev` branch. Submit a Pull Request for this change.

## Create a GitHub release

1. Create a [new Release in GitHub](https://github.com/accessibility-exchange/platform/releases/new)
2. Under "Choose A Tag", specify the new tag named after the release version (e.g. v1.0.0-alpha.6). This will create the git tag when the release is published.
3. Leave the "Target" as "dev" to create the tag and release from the `dev` branch.
4. For the "Release title", specify the same name as the tag/version number.
5. Click "Generate release notes" which essentially pulls in a git log of all the changes since the last release.
6. Review the log of changes for things that can be omitted. For example, the "chore" localization commits can be omitted. We may want to also break off the dependency updates into a separate section.
7. If this is a pre-release will need to check the "Set as a pre-release" checkbox
8. Can click "Save Draft" if you'd like to store the progress on the draft release without publishing it. For example, you want to make more changes to the Release notes, or there are more commits still coming in. This will not create the tag.
9. When you are ready to publish the release click "Publish release" which will create the release and generate the git tag.

## Merge to Staging and Production

1. Locally merge the tagged version into the staging branch and push up to GitHub; ensure your local branches are clean and up-to-date with the GitHub repo before merging. 

   ```
   # Change to your local staging branch
   git checkout staging

   # Fetch from the GitHub repo; assumes your remote is named upstream.
   git fetch upstream

   # Ensure there are no changes in your local staging branch that aren't present in the GitHub staging branch
   git log staging ^upstream/staging

   # Merge your local staging with upstream to make sure they are in sync
   git merge upstream/staging

   # Merge in the tag (replace the {tag name} with the tag you just created
   git merge {tag name}

   # Push the merged changes back up to GitHub. If you have a GitHub fork you can push there first to verify the changes.
   git push upstream staging
   ```
   _**NOTE:** An alternative would be to create a PR from `dev` to `staging` and `production` in GitHub and merge the PR._
2. On GitHub, the [staging branch](https://github.com/accessibility-exchange/platform/tree/staging) will display the GitHub action for mirroring the staging branch from GitHub to the hosted GitLab instance.
3. Once the GitLab instance has been updated, it will trigger a CI/CD job to deploy to Kubernetes. (requires access to see).
4. Once deployed to Kubernetes it will take about several minutes for the pods to be redeployed. (requires access to see).
5. If the staging site deployment is working properly, repeat the above steps for the [`production branch`](https://github.com/accessibility-exchange/platform/tree/production) as needed.

_**NOTE:** If the deployment fails, may need to check the Kubernetes deployment and/or talk to CoLab (the site host) to investigate. Some deployment failures may be related to dependency changes, file permissions, caching, or database._

## Run migrations and seeders

### Update database tables 

_**NOTE:** This is the typical migrations that will be run on staging and production deployments. These should be done automatically as part of the deploy, but can be run manually if needed._

1. Login into Kubernetes cloud dashboard
2. Open one of the application pods
3. Exec into the pod to get access to a shell
4. Put the site into maintenance mode `php artisan down`
5. Update the migrations, `php artisan migrate`
6. Restore the staging site from maintenance mode `php artisan up`

### Wipe/replace and re-seed database

_**NOTE:** This is only required if the dev or staging database needs to be wiped, and/or updated/replaced by data from seeders_

This is typically only going to be needed for the staging deployment. However, up until the initial "production" release, this may also need to be run on production. Will need to run the migration and seeder against staging after a testing phase as well, to reset the state of the deployment.

1. Login into Kubernetes cloud dashboard for staging
2. Open one of the application pods
3. Exec into the pod to get access to a shell
4. Put the staging site into maintenance mode `php artisan down`
5. Update the migrations, clear the database, and run the production seeder `php artisan migrate:fresh --seeder ProductionSeeder`
   1. the production seeder also creates an initial admin account for IRIS. They will need to update the password via the staging site's forgot password flow.
   2. for the dev site, can use the DevSeeder instead. `php artisan migrate:fresh --seeder DevSeeder`
6. Restore the staging site from maintenance mode `php artisan up`

## Create Necessary Admin Accounts

For the production site this should not be needed after the initial "production" release unless new accounts are required. For the staging, this is only needed if the previous step was performed and the database wiped.

1. Login into Kubernetes cloud dashboard for staging
2. Open one of the application pods
3. Exec into the pod to get access to a shell
4. Launch tinker to run Laravel application commands to create the account(s); `php artisan tinker`
5. Create the account for example: `User::factory()->create(['email' => 'email@example.com', 'name' => 'User Name', 'context' => 'administrator'])`. This user will need to reset their password immediately by using the forgot password flow from the staging site.

## Testing

After the site is updated, run through the release test plans (see below) and verify that paths through the system are functioning as expected. Any blocker issues must be addressed immediately.

* [Testing for Community Organization flows](https://github.com/accessibility-exchange/platform/wiki/Testing-for-Community-Organization-flows)
* [Testing for Regulated Organization flows](https://github.com/accessibility-exchange/platform/wiki/Testing-for-Regulated-Organization-flows)
* [Testing for Individual flows](https://github.com/accessibility-exchange/platform/wiki/Testing-for-individual-flows)
* [Testing for Training Participant flows](https://github.com/accessibility-exchange/platform/wiki/Testing-for-Training-Participant-flows)

## Lift Code Freeze

Now that the release has been completed successfully, the repository can again receives merges of new code changes.







