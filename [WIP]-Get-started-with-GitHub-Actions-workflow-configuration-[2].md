# Get started with GitHub Actions [2]

Github Actions configuration basic example:  
* staging changes pull to runner
* check code
* compile everything
* push build to "build_[vesion]" branch
* deploy files to staging environment
* create tag and release
* deploy files to production environment
  
Go to your repository. 
Open `Actions` menu in your repository, click on `Skip this and set up a workflow yourself ->`  
Add this config. You need to adjust it to your workflow.  
Create additional configurations for `developer` deployments, you deploy the code as is, without any requirements. There is no need to compile or deploy static content.
For the `production` branch, you simply download the "build_[version]" **release**, save it, and deploy it to the server as is.  
  
```yml
name: Magenx CI/CD - full build for staging
on:
  pull_request:
    types:
      - closed
      - labeled
    branches:
      - staging

  workflow_dispatch:

jobs:
  build:
    # check if PR merged and has label: build
    if: ${{(github.event.pull_request.merged == true) && (contains(github.event.pull_request.labels.*.name, 'build'))}}
    runs-on: ubuntu-latest
    env:
      composer_user: ${{secrets.composer_user}}
      composer_password: ${{secrets.composer_password}}

      ssh_user: ${{secrets.staging_github_actions_user}}
      ssh_key:  ${{secrets.staging_github_actions_key}}
      ssh_host: ${{secrets.ssh_host}}
      ssh_port: ${{secrets.ssh_port}}

    steps:
    - uses: actions/checkout@v3
      with:
        ref: ${{github.ref_name}}

    # INSTALL MODULES AND UPDATES
    - name: Install modules and updates defined in composer.json, app/code
      id: module
      # check if has label: module | then do composer installation
      if: contains(github.event.pull_request.labels.*.name, 'module')
      run: |
        composer -n -q config -g http-basic.repo.magento.com ${{env.composer_user}} ${{env.composer_password}}
        # install all updated and new modules
        composer install --no-cache --no-interaction --no-dev
        if [[ $? -ne 0 ]]; then
        echo "[!] Check for composer installation errors:"
        exit 1
        fi
    # SETUP DI COMPILE
    - name: Run setup:di:compile
      id: compile
      if: ${{success()}}
      run: |
        composer dump-autoload
        bin/magento setup:di:compile -n
        if [[ $? -ne 0 ]]; then
        echo "[!] Check for compile errors:"
        exit 1
        fi
        composer dump-autoload --no-dev --optimize --apcu
    # DEPLOY STATIC FILES | CSS AND PHTML CHANGES
    - name: Deploy static files
      id: theme
      # static content deploy always
      run: |
        bin/magento setup:static-content:deploy -f -n
        if [[ $? -ne 0 ]]; then
        echo "[!] Check for static content deploy errors:"
        exit 1
        fi
    # DEBUG STEP | CHECK OUTPUTS
    - name: Debug with custom output
      id: debug
      run: |
        bin/magento module:status
        if [[ $? -ne 0 ]]; then
        echo "[!] Check if CLI has no errors:"
        exit 1
        fi
    # GET THE LATEST RELEASE
    - name: Get the latest release
      uses: actions/github-script@v6
      id: latest_release
      with:
        github-token: ${{secrets.token}}
        script: |
          return github.rest.repos.listReleases({
            owner: context.repo.owner,
            repo: context.repo.repo,
            per_page: 1,
            page: 1
          });
        result-encoding: json

    # GET THE LATEST TAG FROM RELEASE
    - name: Get the latest tag for complete build
      id: latest_tag
      run: |
        echo "latest_tag=$(echo '${{steps.latest_release.outputs.result}}' | jq -r '.data[].name' | cut -d_ -f2)" >> ${GITHUB_ENV}
    # SET BUILD VERSION TO ENVIRONMENT VARIABLES
    - name: Set version for complete build
      id: version
      if: ${{success()}}
      run: |
        tag="${{env.latest_tag}}"
        version="${tag:-0.0.0}"
        v=( ${version//./ } )
        [[ "${{(contains(github.event.pull_request.labels.*.name, 'major'))}}" == true ]] && {((v[0]++));v[1]=0;v[2]=0;}
        [[ "${{(contains(github.event.pull_request.labels.*.name, 'minor'))}}" == true ]] && {((v[1]++));v[2]=0;}
        [[ "${{(contains(github.event.pull_request.labels.*.name, 'patch'))}}" == true ]] && {((v[2]++));}
        echo "build_version=build_${v[0]}.${v[1]}.${v[2]}_$(date +%d%m%Y_%H%M%S)" >> ${GITHUB_ENV}
    # PUSH COMPILED CODE TO BRANCH NAMED "BUILD"
    - name: Push compiled code to ${{env.build_version}} branch
      id: build_branch
      if: ${{success()}}
      run: |
        git config user.name "${{github.event.pull_request.user.login}}"
        git config user.email "${{github.event.pull_request.user.login}}@users.noreply.github.com"
        git switch ${{env.build_version}}
        git add . -A
        git commit -m "${{github.sha}}"
        git push origin HEAD:${{env.build_version}} --force
    # CONFIGURE SSH KEYS FOR STAGING DEPLOYMENT
    - name: Configure SSH keys for ${{github.ref_name}} deployment
      id: ssh_config
      run: |
        mkdir -p ~/.ssh/
        echo "${{env.ssh_key}}" > ~/.ssh/github_actions_key
        chmod 600 ~/.ssh/github_actions_key
        cat >> ~/.ssh/config <<EOF
          Host ${{github.ref_name}}
            HostName "${{env.ssh_host}}"
            Port "${{env.ssh_port}}"
            User "${{env.ssh_user}}"
            IdentityFile ~/.ssh/github_actions_key
            StrictHostKeyChecking no
        EOF
    # SSH TO THE STAGING SERVER AND RUN GIT
    - name: SSH to ${{github.ref_name}} server and reset to branch state
      id: deploy
      run: |
        ssh ${{github.ref_name}} "${{env.build_version}}"
```

Staging script `deploy.sh` to restrict **github_actions** user to specific deployment commands only:  
```shell
#!/bin/bash

cd public_html/
git fetch origin ${build_version}
git reset origin/${build_version} --hard
git clean -f -d
bin/magento setup:db:status --no-ansi -n
if [[ $? -ne 0 ]]; then
bin/magento setup:upgrade --keep-generated --no-ansi -n
fi
cacheflush
```
  
Create production release configuration:  

```yml
# build branch PR to production
name: Magenx CI/CD - create tag and release
on:
  pull_request:
    types:
      - closed
      - labeled
    branches:
      - production

  workflow_dispatch:

jobs:
  release:
    # check if PR merged and has label: release
    if: ${{(github.event.pull_request.merged == true) && (contains(github.event.pull_request.labels.*.name, 'release'))}}
    runs-on: ubuntu-latest

    steps:

      # ADD VERSIONS TO ENVIRONMENT VARIABLES
      - name: Get version for magento and release tag
        id: get_versions
        run: |
          echo "magento_version=$(bin/magento --version --no-ansi | awk '{print $NF}')" >> ${GITHUB_ENV}
          echo "release_tag=$(echo ${{github.head_ref}} | cut -d_ -f2)" >> ${GITHUB_ENV}
      # CREATE TAG FOR THE LATEST BUILD
      - name: Create tag for the latest release
        id: tag
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.git.createRef({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: 'refs/tags/${{env.release_tag}}_${{env.magento_version}}',
              sha: context.sha
            })
      # CREATE RELEASE FROM LATEST APPROVED BUILD
      - name: Create release from latest approved build
        id: release
        if: ${{success()}}
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.repos.createRelease({
              owner: context.repo.owner,
              repo: context.repo.repo,
              tag_name: '${{env.release_tag}}_${{env.magento_version}}',
              target_commitish: '${{github.ref_name}}',
              name: '${{github.head_ref}}',
              generate_release_notes: true
            })
```

  
Configuration for production deployment:    
```yml
name: Magenx CI/CD - production reset to the latest release
on:
  release:
    types:
      - published

  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    env:
      ssh_user: ${{secrets.production_github_actions_user}}
      ssh_key:  ${{secrets.production_github_actions_key}}
      ssh_host: ${{secrets.ssh_host}}
      ssh_port: ${{secrets.ssh_port}}

    steps:
      # CONFIGURE SSH KEYS FOR PRODUCTION DEPLOYMENT
      - name: Configure SSH keys for ${{github.event.release.target_commitish}} deployment
        id: ssh_config
        if: ${{success()}}
        run: |
          mkdir -p ~/.ssh/
          echo "${{env.ssh_key}}" > ~/.ssh/github_actions_key
          chmod 600 ~/.ssh/github_actions_key
          cat >> ~/.ssh/config <<EOF
            Host ${{github.event.release.target_commitish}}
              HostName "${{env.ssh_host}}"
              Port "${{env.ssh_port}}"
              User "${{env.ssh_user}}"
              IdentityFile ~/.ssh/github_actions_key
              StrictHostKeyChecking no
          EOF
      # SSH TO PRODUCTION SERVER
      - name: SSH to ${{github.event.release.target_commitish}} server and pull release
        id: deploy
        run: |
          ssh ${{github.event.release.target_commitish}} "${{github.event.release.target_commitish}}"
```
  
Create labeler configuration to create PR labels
```yml
name: "Magenx CI/CD - pull request labeler"
on:
- pull_request_target

jobs:
  triage:
    permissions:
      contents: read
      pull-requests: write
    runs-on: ubuntu-latest
    steps:
    - uses: actions/labeler@v4
      with:
        repo-token: "${{secrets.token}}"
```
Navigate to repository settings, and add your **Secrets** variables, `ssh username`, `port`, `ip address` and `github_actions key` related to your environment:  

```bash
      ssh_user: ${{secrets.production_githug_actions_user}}
      ssh_key:  ${{secrets.production_githug_actions_key}}
      ssh_host: ${{secrets.ssh_host}}
      ssh_port: ${{secrets.ssh_port}}
```
