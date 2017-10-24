# blambda development guide

## Initial Setup

See the [README](https://github.com/balihoo/blambda/blob/develop/README.md) for details on the initial setup and how to use blambda from the command-line.

## Creating a dev environment

First, create a development environment:

```bash
./ve_setup.sh  # this uses pyenv to create a virtualenv and install all requirements
```

Install blambda to that environment in editable/develop mode.  Using the `-e`/`--editable` flag means that the package will be installed from your dev directory so that running `blambda` will use your latest updates.
```bash
pip install -e {path-to-your-repo}
# e.g. 
# pip install -e .  # relative paths are fine
# pip install -e ~/Code/blambda # so are absolute
```

## Debugging with jetbrains products

To use the intellij debugger, set up a run configuration using
[`debug_runner.py`](https://github.com/balihoo/blambda/blob/develop/debug_runner.py).  The cmd-line arguments can be passed in using the `Script parameters` option:

![debugging configuration](images/debugging_blambda_intellij.png)

## Basic structure

blambda uses [Sub-commands](https://docs.python.org/3.6/library/argparse.html#sub-commands) for distinct 
sets of functionality -- see [`blambda/__main__.py`](https://github.com/balihoo/blambda/blob/develop/blambda/__main__.py) for the mapping of subcommands to code.

See [`findfunc.py`](https://github.com/balihoo/blambda/blob/develop/blambda/utils/findfunc.py) for details on how blambda searches a directory tree for lambda function code, and [`lambda_manifest.py`](https://github.com/balihoo/blambda/blob/develop/blambda/utils/lambda_manifest.py) to see how blambda parses a manifest and uses the path to name and group functions.

## The manifest file

#### manifest json
The required manifest `{function_name}.json` file contains all the lambda function metadata.  Any json with the `{ "blambda": "manifest" }` key-value pair will be recognized as a manifest file.  A rough example json is shown below.

```json
{
  "blambda": "manifest",
  "dependencies": {
    "dependency_name": "dependency_version",
    "dep2": "1.0.a"
  },
  "options": {
    "Description": "what it does",
    "Timeout": 300,
    "Runtime": "node or python"
  },
  "permissions": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams",
        "logs:FilterLogEvents",
        "logs:GetLogEvents"
      ],
      "Resource": [
        "arn:aws:logs:*:*:*"
      ]
    }
  ],
  "source files": [
    "filename.py",
    ["../shared_lib/shared_code.py", "shared_code.py"]
  ]
}
```

#### lambda function naming

See [`test_lambda_manifest.py`](https://github.com/balihoo/blambda/blob/develop/tests/test_lambda_manifest.py) and [`test_findfunc.py`](https://github.com/balihoo/blambda/blob/develop/tests/test_findfunc.py) for more detailed examples on how lambda functions should be named / searched for.

The directory and filename of the manifest json file are used to create a lambda function name.  For example, given the  following directory tree: 
```
bundle
├── config.py
├── html.json
├── html.py
└── test_html.py
```
The function will be deployed as `fulfillment_bundle_html_{env_name}` (e.g. `fulfillment_bundle_html_dev`).  

From the blambda cmd-line, the lambda function can be accessed using `bundle/html`, e.g.:

```bash
blambda deps bundle/html
```

If the function name and directory name are collapsed if they match, e.g.
```
rest
├── restclient.py
├── rest.json
└── rest.py
```

Would produce `fulfillment_rest_dev`.  Both short and long forms work from the cmd-line:
```bash
blambda deps rest/rest
blambda deps rest
```

