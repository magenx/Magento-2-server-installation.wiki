# Get started with GitHub Actions
You have successfully installed the server and Magento 2 and are ready to start development.  

For development and code deployment, please create a free Github account:  
[https://github.com/pricing](https://github.com/pricing)  

Github pros:
* disaster recovery - secure code backup.
* no malware - reset files to the state in the repository.
* easy maintenance - developers do not need to log in to the server.
* approved modifications - track of all the changes.
* support desk - tickets and issues resolution.
  
Create a `private` repository for your production store files. Name it as your store or e-commerce brand name.  
   
Change `env.php` to a file containing system `$_ENV[]` variables instead of real values:  
```php
<?php
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__, '/../../../.env');
$dotenv->load();
return [
    'backend' => [
        'frontName' => $_ENV['MAGENTO_ADMIN_PATH']
    ],
    'remote_storage' => [
        'driver' => 'file'
    ],
    'queue' => [
        'amqp' => [
            'host' => '127.0.0.1',
            'port' => '5672',
            'user' => 'magento',
            'password' => $_ENV['MAGENTO_RABBITMQ_PASSWORD'],
            'virtualhost' => '/'
        ],
        'consumers_wait_for_messages' => 0
    ],
    'crypt' => [
        'key' => $_ENV['MAGENTO_CRYPT_KEY']
    ],
    'db' => [
        'table_prefix' => '',
        'connection' => [
            'default' => [
                'host' => 'localhost',
                'dbname' => $_ENV['MAGENTO_DATABASE_NAME'],
                'username' => $_ENV['MAGENTO_DATABASE_USER'],
                'password' => $_ENV['MAGENTO_DATABASE_PASSWORD'],
                'model' => 'mysql4',
                'engine' => 'innodb',
                'initStatements' => 'SET NAMES utf8;',
                'active' => '1',
                'driver_options' => [
                    1014 => false
                ]
            ]
        ]
    ],
    'resource' => [
        'default_setup' => [
            'connection' => 'default'
        ]
    ],
    'x-frame-options' => 'SAMEORIGIN',
    'MAGE_MODE' => $_ENV['MAGENTO_MODE'],
    'session' => [
        'save' => 'redis',
        'redis' => [
            'host' => '127.0.0.1',
            'port' => '6379',
            'password' => $_ENV['MAGENTO_REDIS_PASSWORD'],
            'timeout' => '2.5',
            'persistent_identifier' => $_ENV['MAGENTO_REDIS_PREFIX'].'_session',
            'database' => $_ENV['MAGENTO_REDIS_SESSION_DATABASE'],
            'compression_threshold' => '2048',
            'compression_library' => 'lz4',
            'log_level' => '3',
            'max_concurrency' => '6',
            'break_after_frontend' => '5',
            'break_after_adminhtml' => '30',
            'first_lifetime' => '600',
            'bot_first_lifetime' => '60',
            'bot_lifetime' => '7200',
            'disable_locking' => '0',
            'min_lifetime' => '60',
            'max_lifetime' => '2592000',
            'sentinel_master' => '',
            'sentinel_servers' => '',
            'sentinel_connect_retries' => '5',
            'sentinel_verify_master' => '0'
        ]
    ],
    'cache' => [
        'frontend' => [
            'default' => [
                'id_prefix' => $_ENV['MAGENTO_REDIS_PREFIX'].'_',
                'backend' => 'Magento\\Framework\\Cache\\Backend\\Redis',
                'backend_options' => [
                    'server' => '127.0.0.1',
                    'database' => $_ENV['MAGENTO_REDIS_CACHE_DATABASE'],
                    'persistent' => $_ENV['MAGENTO_REDIS_PREFIX'].'_cache',
                    'port' => '6380',
                    'password' => $_ENV['MAGENTO_REDIS_PASSWORD'],
                    'compress_data' => '1',
                    'compression_lib' => 'l4z',
                    'preload_keys' => [
                                        $_ENV['MAGENTO_REDIS_PREFIX'].'_EAV_ENTITY_TYPES',
					$_ENV['MAGENTO_REDIS_PREFIX'].'_GLOBAL_PLUGIN_LIST',
					$_ENV['MAGENTO_REDIS_PREFIX'].'_DB_IS_UP_TO_DATE',
					$_ENV['MAGENTO_REDIS_PREFIX'].'_SYSTEM_DEFAULT',
                          ]
		]
	]
    ],
        'allow_parallel_generation' => false
    ],
    'lock' => [
        'provider' => 'db'
    ],
    'directories' => [
        'document_root_is_pub' => true
    ],
    'http_cache_hosts' => [
        [
            'host' => '127.0.0.1',
            'port' => '8081'
        ]
    ],
    'cache_types' => [
        'config' => 1,
        'layout' => 1,
        'block_html' => 1,
        'collections' => 1,
        'reflection' => 1,
        'db_ddl' => 1,
        'compiled_config' => 1,
        'eav' => 1,
        'customer_notification' => 1,
        'full_page' => 1,
        'config_integration' => 1,
        'config_integration_api' => 1,
        'translate' => 1,
        'config_webservice' => 1
    ],
    'downloadable_domains' => [
        $_ENV['MAGENTO_DOMAIN']
    ],
	'system' => [
        'default' => [
            'catalog' => [
                'search' => [
                    'engine' => 'elasticsearch7',
                    'elasticsearch7_server_hostname' => '127.0.0.1',
                    'elasticsearch7_enable_auth' => '1',
                    'elasticsearch7_server_port' => '9200',
                    'elasticsearch7_index_prefix' => 'magento_indexer_'.$_ENV['MAGENTO_DOMAIN'],
                    'elasticsearch7_username' => 'magento_indexer',
                    'elasticsearch7_password' => $_ENV['MAGENTO_INDEXER_PASSWORD']
                ]
            ]
        ]
    ],
    'install' => [
        'date' => 'Thu, 11 Aug 2022 10:47:18 +0000'
    ]
];
```  
System variables are already written in `/home/USER/.env` config.
Later this will give you the opportunity to transfer interchangeable files between production and developer deployments.  
  
If you are on the same server, then install `composer require vlucas/phpdotenv` and prepare 2 additional folders and system users for future `developer` and `staging` Github repositories.  

```bash
#!/bin/bash

MAGENX_CONFIG_PATH="/opt/magenx/config"
MAGENTO_VERSION=$(awk -F'"' '/MAGENTO_VERSION=/ {print $2}' ${MAGENX_CONFIG_PATH}/magento)
MAGENTO_DOMAIN=$(awk -F'"' '/MAGENTO_DOMAIN=/ {print $2}' ${MAGENX_CONFIG_PATH}/magento)
MAGENTO_PRODUCTION_OWNER=$(awk -F'"' '/MAGENTO_OWNER=/ {print $2}' ${MAGENX_CONFIG_PATH}/magento)
PHP_FPM_POOL_PATH=$(awk -F: '/php-fpm pool/ {print $NF}' ${MAGENX_CONFIG_PATH}/install.log)

for MAGENTO_OWNER in staging developer
do
## set root path
MAGENTO_ROOT_PATH="/home/${MAGENTO_OWNER}/public_html"

## create databases and users for staging and developer:  
MAGENTO_DATABASE_PASSWORD_GEN=$(head -c 500 /dev/urandom | tr -dc 'a-zA-Z0-9%^&=+_{}()<>-' | fold -w 15 | head -n 1)
MAGENTO_DATABASE_PASSWORD="${MAGENTO_DATABASE_PASSWORD_GEN}${RANDOM}"
MAGENTO_DATABASE_HASH="$(openssl rand -hex 2)"
MAGENTO_DATABASE_HOST="localhost" 
MAGENTO_DATABASE_NAME="${MAGENTO_DOMAIN//[-.]/}_m${MAGENTO_VERSION}_${MAGENTO_DATABASE_HASH}_${MAGENTO_OWNER}" 
MAGENTO_DATABASE_USER="${MAGENTO_DOMAIN//[-.]/}_m${MAGENTO_VERSION}_${MAGENTO_DATABASE_HASH}"

mariadb <<EOMYSQL
CREATE USER '${MAGENTO_DATABASE_USER}'@'${MAGENTO_DATABASE_HOST}' IDENTIFIED BY '${MAGENTO_DATABASE_PASSWORD}';
CREATE DATABASE ${MAGENTO_DATABASE_NAME};
GRANT ALL PRIVILEGES ON ${MAGENTO_DATABASE_NAME}.* TO '${MAGENTO_DATABASE_USER}'@'${MAGENTO_DATABASE_HOST}' WITH GRANT OPTION;
exit
EOMYSQL

echo "
########################################################
## DATABASE FOR ${MAGENTO_OWNER} ##
MAGENTO_DATABASE_HOST="${MAGENTO_DATABASE_HOST}"
MAGENTO_DATABASE_NAME="${MAGENTO_DATABASE_NAME}"
MAGENTO_DATABASE_USER="${MAGENTO_DATABASE_USER}"
MAGENTO_DATABASE_PASSWORD="${MAGENTO_DATABASE_PASSWORD}"
"
########################################################

## copy main php-fpm pool config
cd ${PHP_FPM_POOL_PATH%/*}
cp ${MAGENTO_PRODUCTION_OWNER}.conf ${MAGENTO_OWNER}.conf
sed -i "s/\[${MAGENTO_PRODUCTION_OWNER}]/\[${MAGENTO_OWNER}\]/" ${MAGENTO_OWNER}.conf

## add new users and home folders
MAGENTO_PHP_USER="php-${MAGENTO_OWNER}"
useradd -d ${MAGENTO_ROOT_PATH%/*} -s /bin/bash ${MAGENTO_OWNER}
mkdir -p ${MAGENTO_ROOT_PATH}
useradd -M -s /sbin/nologin -d ${MAGENTO_ROOT_PATH%/*} ${MAGENTO_PHP_USER}
usermod -g ${MAGENTO_PHP_USER} ${MAGENTO_OWNER}
chmod 711 ${MAGENTO_ROOT_PATH%/*}

chown -R ${MAGENTO_OWNER}:${MAGENTO_PHP_USER} ${MAGENTO_ROOT_PATH}
chmod 2750 ${MAGENTO_ROOT_PATH}
setfacl -R -m m:rx,u:${MAGENTO_OWNER}:rwx,g:${MAGENTO_PHP_USER}:r-x,o::-,d:u:${MAGENTO_OWNER}:rwx,d:g:${MAGENTO_PHP_USER}:r-x,d:o::- ${MAGENTO_ROOT_PATH}

## let nginx to read and pass files to php-fpm
setfacl -R -m u:nginx:r-x,d:u:nginx:r-x ${MAGENTO_ROOT_PATH}

cd ${MAGENTO_ROOT_PATH%/*}
## update system environmental variables in `.env` config per user:  
cp /home/${MAGENTO_PRODUCTION_OWNER}/.env .
sed -i "s/MAGENTO_MODE=.*/MAGENTO_MODE="${MAGENTO_OWNER}"/" .env
sed -i "s/MAGENTO_REDIS_SESSION_DATABASE=.*/MAGENTO_REDIS_SESSION_DATABASE="$(shuf -i5-16 -n1)"/" .env
sed -i "s/MAGENTO_REDIS_CACHE_DATABASE=.*/MAGENTO_REDIS_SESSION_DATABASE="$(shuf -i5-16 -n1)"/" .env
sed -i "s/MAGENTO_REDIS_CACHE_PREFIX=.*/MAGENTO_REDIS_CACHE_PREFIX="${MAGENTO_OWNER}"/" .env
sed -i "s/MAGENTO_DATABASE_NAME=.*/MAGENTO_DATABASE_NAME="${MAGENTO_DATABASE_NAME}"/" .env
sed -i "s/MAGENTO_DATABASE_USER=.*/MAGENTO_DATABASE_USER="${MAGENTO_DATABASE_USER}"/" .env
sed -i "s/MAGENTO_DATABASE_PASSWORD=.*/MAGENTO_DATABASE_PASSWORD="${MAGENTO_DATABASE_PASSWORD}"/" .env

cd ${MAGENTO_ROOT_PATH}
## let user developer to write in developer mode
if [[ "${MAGENTO_OWNER}" == "developer" ]]; then
su ${MAGENTO_OWNER} -s /bin/bash -c "mkdir -p {generated,var,var/tmp,pub/media,pub/static}"
setfacl -R -m u:${MAGENTO_OWNER}:rwx,g:${MAGENTO_PHP_USER}:rwx,o::-,d:u:${MAGENTO_OWNER}:rwx,d:g:${MAGENTO_PHP_USER}:rwx,d:o::- generated var pub/media pub/static
fi

## staging will be the same as production!
if [[ "${MAGENTO_OWNER}" == "staging" ]]; then
su ${MAGENTO_OWNER} -s /bin/bash -c "mkdir -p {var,var/tmp,pub/media}"
setfacl -R -m u:${MAGENTO_OWNER}:rwx,g:${MAGENTO_PHP_USER}:rwx,o::-,d:u:${MAGENTO_OWNER}:rwx,d:g:${MAGENTO_PHP_USER}:rwx,d:o::- var pub/media
fi

## generate ssh keys
cd ${MAGENTO_ROOT_PATH%/*}
mkdir -p .ssh
MAGENTO_OWNER_SSHKEY="${MAGENTO_OWNER}_sshkey"
ssh-keygen -o -a 256 -t ed25519 -f ${MAGENX_CONFIG_PATH}/${MAGENTO_OWNER_SSHKEY} -C "magento ${MAGENTO_DOMAIN} for ${MAGENTO_OWNER}" -q -N ""
cat ${MAGENX_CONFIG_PATH}/${MAGENTO_OWNER_SSHKEY}.pub > .ssh/authorized_keys

GITHUB_ACTIONS_SSHKEY="github_actions_sshkey_for_${MAGENTO_OWNER}"
ssh-keygen -o -a 256 -t ed25519 -f ${MAGENX_CONFIG_PATH}/${GITHUB_ACTIONS_SSHKEY} -C "github actions ${MAGENTO_DOMAIN} for ${MAGENTO_OWNER}" -q -N ""
deploy_command="command=\"build_version=\${SSH_ORIGINAL_COMMAND} ${MAGENTO_ROOT_PATH%/*}/deploy.sh\" "
awk -v var="${deploy_command}" '{print var $0}' ${MAGENX_CONFIG_PATH}/${GITHUB_ACTIONS_SSHKEY}.pub >> .ssh/authorized_keys

done
```
For security reasons we need some basic isolation between users and code. Now you have 3 separate environments, with own permissions and web stack components configuration.  
  
Export configuration settings: `bin/magento app:config:dump scopes themes`  
  
If you will be using `2` separate `droplets` replica then you just need to change the domain name and system variables accordingly.  
  
In any case in the root folder `public html/` edit `.gitignore` so that magento is tracked by git ( all other folders and files should be ignored, `.gitignore` the required file, because when deploying `git` for security reasons will clean up all files it doesn't know about )  
  
All compiled files will be tracked and deployed to the server as is. You will receive a complete build ready to work on the production environment.  
  
So you are ready to initiate git in your production environment:  

```bash
git init -b production
git add . -A
git commit -m "init push to production"
git remote add origin http://[link to your production github repository]
git push -u origin production
```

Push your files to your Github repository, to the branch `production`. To push to Github, use your [personal token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).  
You will never **push** from this server from now on, only **pull/reset** to the server from Github.  Using only **deploy keys** in **read-only** access to the repository from the server.  

Going back to Github create two more separate branches for `developer` and `staging` code.  

When you have created repositories and committed your files, you can create `Actions`.  
Github Actions will allow you to build and deploy remotely and automatically as soon as you make any changes to your files.

This will be your conditionally "serverless" development and deployment.

... read next ->