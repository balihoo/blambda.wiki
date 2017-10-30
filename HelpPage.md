# Blamda help pages

## blambda --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management
       [-h] [--version] [-v]
       {new,deploy,exec,deps,update,stale,config,logs,show,local,test,ide,validate}
       ...

positional arguments:
  {new,deploy,exec,deps,update,stale,config,logs,show,local,test,ide,validate}
    new                 create a new lambda function
    deploy              package and deploy lambda functions
    exec                Execute python lambda functions. This executes the
                        deployed function on AWS.
    deps                prepare development of python lambda functions
    update              update the dependencies for the specified lambda
                        functions
    stale               list functions that need updating
    config              configure blambda
    logs                Get cloudwatch log events for a lambda function. Json
                        output can be fed into tools like decider/dec_stats
    show                List local functions
    local               Execute a command locally
    test                Run unittests for a given set of functions
    ide                 Insert a function's base / lib dirs into intellij's
                        indexing path. This works by rewriting the project's
                        *.iml file, inserting the proper paths as source
                        directories.
    validate            Check for common errors

optional arguments:
  -h, --help            show this help message and exit
  --version             echo version number and exit
  -v, --verbose         verbose output

 ```

## blambda new --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management new
       [-h] [--nodir] [--runtime {python27,python36,coffee}] function_name

create a new lambda function

positional arguments:
  function_name         the base name of the function

optional arguments:
  -h, --help            show this help message and exit
  --nodir               do not create a directory
  --runtime {python27,python36,coffee}
                        which lambda runtime (default: python36

 ```

## blambda deploy --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management deploy
       [-h] [--prefix PREFIX] [--account ACCOUNT] [--env ENV] [--role ROLE]
       [--file FILE] [--dryrun]
       [function_names [function_names ...]]

package and deploy lambda functions

positional arguments:
  function_names       the base name of the function

optional arguments:
  -h, --help           show this help message and exit
  --prefix PREFIX      the prefix for the function
  --account ACCOUNT    the account to use for resource permissions
  --env ENV            the environment this function will run in
  --role ROLE          the arn of the IAM role to apply
  --file FILE          filename containing function names
  --dryrun, --dry-run  do not actually send anything to lambda

 ```

## blambda  --help

```bash
blambda-env                       dev_shaless.json                  .git/                             overrides.json                    schema                            
branches                          dev_shas.json                     .gitignore                        python/                           stage_shaless.json                
cloud_formation/                  ffdocs/                           .idea/                            .python-version                   stage_shas.json                   
config.py.tt2                     fulfillment-lambda-functions.iml  node/                             README.md                         terraform/                        

 ```

## blambda exec --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management exec
       [-h] [--payload PAYLOAD] [--prefix PREFIX] [--env ENV] function_name

Execute python lambda functions. This executes the deployed function on AWS.

positional arguments:
  function_name      the base name of the function

optional arguments:
  -h, --help         show this help message and exit
  --payload PAYLOAD  the payload function
  --prefix PREFIX    the prefix for the function
  --env ENV          the environment this function will run in

 ```

## blambda deps --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management deps
       [-h] [-c] [-p] [-e] [--file FILE] [function_names [function_names ...]]

prepare development of python lambda functions

positional arguments:
  function_names  the base name of the function

optional arguments:
  -h, --help      show this help message and exit
  -c, --clean     clean environment
  -p, --prod      production. Install no dev deps
  -e, --echo-env  return which blambda virtualenv is used
  --file FILE     filename containing function names

 ```

## blambda update --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management update
       [-h] [--allpy] [--allnode] [--only ONLY [ONLY ...]] [--file FILE]
       [--override OVERRIDE]
       [function_names [function_names ...]]

update the dependencies for the specified lambda functions

positional arguments:
  function_names        the base names of the lambda functions

optional arguments:
  -h, --help            show this help message and exit
  --allpy               update all python functions
  --allnode             update all node functions
  --only ONLY [ONLY ...]
                        only update these deps
  --file FILE           filename containing lambda function names
  --override OVERRIDE   filename of a json file containing the dependency
                        section of a manifest to use instead of the latest
                        versions


 ```

## blambda stale --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management stale
       [-h] [--file FILE] [--env {dev,stage,prod}] [--format {json,human}]
       [--show-diffs]

list functions that need updating

optional arguments:
  -h, --help            show this help message and exit
  --file FILE           filename to write output to
  --env {dev,stage,prod}
                        Which env (default: dev)
  --format {json,human}
                        Output format (default: human)
  --show-diffs, --diffs
                        show the diff for each function



 ```

## blambda config --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management config
       [-h]
       {set_local,set_global,get}
       {region,environment,role,application,account,template_fill,all} [value]

configure blambda

positional arguments:
  {set_local,set_global,get}
  {region,environment,role,application,account,template_fill,all}
  value                 the value to give to the variable

optional arguments:
  -h, --help            show this help message and exit

 ```

## blambda logs --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management logs
       [-h] [--prefix PREFIX] [--env ENV] [-v] [-H] [-j] [-f FROMDT] [-t TO]
       [-r FILTER] [--max MAX]
       function_name

Get cloudwatch log events for a lambda function. Json output can be fed into
tools like decider/dec_stats

positional arguments:
  function_name         the base name of the function

optional arguments:
  -h, --help            show this help message and exit
  --prefix PREFIX       the prefix for the function
  --env ENV             dev or stage or something
  -v, --verbose         verbose information
  -H, --human           use human readable timestamps
  -j, --json            output valid json
  -f FROMDT, --from FROMDT
                        start time
  -t TO, --to TO        end time
  -r FILTER, --filter FILTER
                        regex to filter by
  --max MAX             maximum number of records to fetch

 ```

## blambda show --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management show [-h]

List local functions

optional arguments:
  -h, --help  show this help message and exit

```

## blambda local --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management local
       [-h] [--payload PAYLOAD] function_name

Execute a command locally

positional arguments:
  function_name      the base name of the function

optional arguments:
  -h, --help         show this help message and exit
  --payload PAYLOAD  file containing json params to send to the function

 ```

## blambda test --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management test
       [-h] [function_names [function_names ...]]

Run unittests for a given set of functions

positional arguments:
  function_names  the base(s) name of the function

optional arguments:
  -h, --help      show this help message and exit



 ```

## blambda ide --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management ide
       [-h] [--dry-run] function_name

Insert a function's base / lib dirs into intellij's indexing path. This works
by rewriting the project's *.iml file, inserting the proper paths as source
directories.

positional arguments:
  function_name  the base name of the function

optional arguments:
  -h, --help     show this help message and exit
  --dry-run      print to stdout instead of rewriting the file


 ```

## blambda validate --help

```bash
usage: Balihoo Command Line Tools for AWS Lambda function management validate
       [-h] function_names [function_names ...]

Check for common errors

positional arguments:
  function_names  the base name of the function

optional arguments:
  -h, --help      show this help message and exit
