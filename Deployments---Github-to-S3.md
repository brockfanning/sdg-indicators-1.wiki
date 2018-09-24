When deciding how to deploy and host the "production" version of your National Reporting Platform (NRP), you have many choices. This article will discuss one possible choice: deploying to Amazon Web Services (AWS) S3.

## Why (and why not) Amazon Web Services S3?

S3 is first and foremost a file storage and delivery service. It's main functions are to:
1. store files
2. receive requests for those files
3. deliver the requested files to the requester

If your NRP is a dynamic site -- in other words, if its files are built "on the fly" -- then S3 will not be sufficient for you. Examples of dyanmic site systems are [Ruby on Rails](https://rubyonrails.org/), [Laravel](https://laravel.com/), [Django](https://www.djangoproject.com/). If you are in this boat, this article may not be useful for you.

If your NRP is a static site -- in other words, if its files are pre-built -- then S3 provides everything you need for hosting. Examples of static site systems are [Jekyll](https://jekyllrb.com/), [Hugo](https://gohugo.io/), and [Gatsby](https://www.gatsbyjs.org/). S3 is an attractive choice for these kinds of sites, because of its low cost of (typically) less than $3/month.

## Signing up for Amazon Web Services

If you have not already signed up for Amazon Web Services, do that first. Start [here](https://aws.amazon.com) and follow the steps to sign up.

## Setting up an IAM account

Next you'll need to generate an "IAM" account, which is like an account inside your account. (IAM accounts can have a more limited set of specific permissions.) To do this, first go to the [AWS console](https://console.aws.amazon.com). Then select "IAM" under "Services":

[[https://github.com/brockfanning/sdg-indicators-1.wiki/blob/master/images/github-to-s3--go-to-iam.png|alt=Going to IAM from AWS console]]

Select "Users" in the left sidebar, and then select "Add user".

![Start adding a new user](/images/github-to-s3--add-new-user--start.png)

Give it any username (such as "Deployer") and check the box next to "Programmatic access". Then select "Next: Permissions".

![Entering a username](/images/github-to-s3--add-new-user--username.png)

Select "Attach existing policies directly". Then check the box next to "AdministratorAccess", and select "Next: Review".

![Attaching a policy](/images/github-to-s3--add-new-user--policy.png)

If everything looks right, select "Create user". Then select "Download CSV" to download a copy of your credentials. Save this file on your computer in a safe place. You will need to refer to it later. **You should never send/upload/show this file to anyone!**

## Setting up an S3 bucket

Now switch over to S3, by selecting "S3" under "Services":

![Going to S3 from AWS console](/images/github-to-s3--go-to-s3.png)

Select "Create bucket". Under "Bucket Name", enter the domain name that end-users will use to view your NRP. For example, "www.my-sdg-nrp.org". Under "Region", select an appropriate region. Then select "Next".

![Creating an S3 bucket](/images/github-to-s3--bucket--create.png)

Continue through the options, leaving everything at defaults, by click "Next" all the way to the end, and then "Create bucket"

After, select the bucket's name to continue configuration.

![Configure the S3 bucket](/images/github-to-s3--bucket--configurate.png)

Select the "Properties" tab, and then click anywhere in the "Static website hosting" block.

![Open the static website settings](/images/github-to-s3--bucket--website--open.png)

Then select the option for "Use this bucket to host a website". Enter the suggested "index.html" for "Index document", and "error.html" for "Error document". Then select "Save".

![Enable the static website settings](/images/github-to-s3--bucket--website--enable.png)

## Automating the deployments

You now have an empty bucket ready to hold your NRP. You could manually upload files to it, but let's instead learn how to automate the deployments. This will be a huge time-saver, especially if the NRP is going to be updated often.

One of the most common ways to automate deployments is to treat your version control repository as the trigger. For example, if your code is hosted on Github, then any update to the Github repository could "trigger" a deployment.

However, you likely want to maintain some control by narrowing the trigger to a particular "branch". As this is the **production** version of the NRP, the usual choice for the triggering branch is "master".

So let's look at an example of how to trigger a deployment with each push to your Github repository's master branch. Popular "continuous integration" services that can be used free are CircleCI and TravisCI, both of which provide some built-in support for deployment to S3. We'll detail a [CircleCI + S3](https://circleci.com/docs/2.0/deployment-integrations/#aws) setup here, but a TravisCI + S3 setup is also explained [here](https://docs.travis-ci.com/user/deployment/s3/).

### CircleCI and S3

If you have not already, you'll need to set up your Github repository to be "followed" by CircleCI. This means that CircleCI will begin to watch the repository for pushes, and will then decide (based on some configuration) whether to take any actions.

#### CircleCI setup (if not already done)

1. Login to [Github.com](https://github.com)
2. In the same browser, go to [CircleCI.com](https://circleci.com) and choose "Login with Github".
3. In the top-left drop-down, select the organization that your NRP repository is in. (If not already selected.)
4. Select "Add projects" in the left sidebar.
5. Across from your NRP repository, select "Set Up Project".
6. Click "Start building" at the bottom. (This may trigger a build that will fail, but just ignore that for now.)

#### CircleCI credential variables

Now we need to tell CircleCI our credentials for logging into S3. Open the credentials.csv file that you downloaded above (from the "Setting up an IAM account" section). In CircleCI, go to the Edit page for your project. Look for the cog icon in the upper right:

![Cog icon for editing settings for a project in CircleCI](/images/github-to-s3--circleci--cog.png)

Next select "Environment Variables" in the left sidebar. Use the "Add variable" button to add these 2 variables: AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY. Use the credentials.csv file to find the values to use.

![Adding variable for Access ID in CircleCI](/images/github-to-s3--circleci--variables--id.png)

![Adding variable for Access secret in CircleCI](/images/github-to-s3--circleci--variables--secret.png)

#### CircleCI configuration file

Next you will need tell CircleCI what to listen for, and what to do. If you are already using CircleCI with this project (such as for testing, or for staging deployments) then you already have a `.circleci/config.yml` file. If you are not already using CircleCI, then you will need to implement this file, per your specific site's build process. See [here](https://circleci.com/docs/2.0/configuration-reference/) for documentation.

The example "job" below shows how CircleCI can be told to deploy a Jekyll site to an S3 bucket called "www.my-sdg-nrp.org". The site is being built in a "build_prod" job, and then deployed to S3 in a "deploy_prod" job. The "deploy" workflow at the end shows how the master branch is being used to trigger both jobs.

```
jobs:
  build_prod:
    docker:
      - image: circleci/ruby:2.5.1
    working_directory: ~/repo
    steps:
      - checkout
      - restore_cache:
          key: test-dependencies-{{ checksum "Gemfile.lock" }}
      - run:
          name: Install Ruby dependencies
          command: bundle check --path=vendor/bundle || bundle install --path=vendor/bundle
      - save_cache:
          key: test-dependencies-{{ checksum "Gemfile.lock" }}
          paths:
            - vendor/bundle
      - run:
          name: Build the Jekyll site
          command: bundle exec jekyll build --config _config_prod.yml
      - persist_to_workspace:
          root: ~/repo
          paths:
            - _site
  deploy_prod:
    docker:
      - image: circleci/python:2.7-jessie
    working_directory: ~/repo
    steps:
      - checkout
      - attach_workspace:
          at: /tmp/build
      - run:
          name: Install awscli
          command: sudo pip install awscli
      - run:
          name: Deploy to S3
          command: aws s3 sync --acl public-read --sse --delete /tmp/build/_site s3://www.my-sdg-nrp.org
workflows:
  version: 2
  deploy:
    jobs:
      - build_prod:
          filters:
            branches:
              only: master
      - deploy_prod:
          requires:
            - build_prod
          filters:
            branches:
              only: master

```

After these jobs run, the site should be viewable at the default AWS domain name, such as "http://www.my-sdg-nrp.org.s3-website-us-east-1.amazonaws.com/".

## Next steps

A few more steps are recommended to get a production-worthy hosting/deployment setup. They are:

1. Procure your desired domain name from a DNS provider.
1. Get a free SSL certificate from Let's Encrypt.
1. Add Amazon's "Cloudfront" as a CDN in front of S3, using the domain name and SSL certificate.

We will cover these steps in a future post.