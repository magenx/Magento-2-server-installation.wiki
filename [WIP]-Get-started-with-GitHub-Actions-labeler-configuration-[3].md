# Get started with GitHub Actions 

Labeler configuration:  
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
Labels for every path configuration:  

```yml
github:
  - .github/*
  - .github/**/*

composer:
  - composer.json
  - composer.lock

javascript:
  - '**/*.js'

css:
  - '**/*.css'

less:
  - '**/*.less'

xml:
  - '**/*.xml'

csv:
  - '**/*.csv'

json:
  - '**/*.json'

phtml:
  - '**/*.phtml'

php:
  - '**/*.php'

theme:
  - any: ['app/design/**']
  - all: ['!app/design/**/Magento/**', '!vendor/magento/**']

module:
  - app/code/**
  - vendor/**
  - composer.json
  - composer.lock
  
config:
  - app/etc/config.php

env:
  - app/etc/env.php

di:
  - app/etc/di.xml

'magento core code':
  - vendor/magento/**
  - app/code/Magento/**

'magento core theme':
  - vendor/magento/*theme*/**
  - app/design/**/Magento/**
```